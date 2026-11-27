# Migrating from Upstash Search

Upstash Search (`@upstash/search`) is schemaless and embeds the whole `content` object. Redis Search (`redis.search` in `@upstash/redis`) indexes the documents you store in Redis against a schema you declare, and only `s.hybrid()` fields are searchable by meaning. See [../search/commands/querying.md](../search/commands/querying.md#hybrid-search) for the hybrid query rules.

## What maps to what

| Upstash Search | Redis Search |
| --- | --- |
| Index created on first `upsert` | `redis.search.createIndex()` with a schema, once |
| `index.upsert({ id, content, metadata })` | `redis.json.set("movie:" + id, "$", { ...content, ...metadata })` |
| `content` fields | Schema fields: `s.hybrid()` to search by meaning, `s.string()`, `s.keyword()`, `s.number()` |
| `metadata` fields | Returned without being in the schema. Add them to the schema to filter on them |
| `index.search({ query })` | `index.query()` with `$rrf` over a full-text filter and `$ann` |
| `semanticWeight` | `weight` on the retrievers |
| `filter: "genre = 'sci-fi'"` | `{ genre: "sci-fi" }` on every retriever |
| `reranking`, `inputEnrichment` | No equivalent |
| `limit` defaults to 5 | `limit` defaults to 10 |
| Result `{ id, content, metadata, score }` | Result `{ key, score, data }` |
| `index.fetch()` | `redis.json.get()`, `redis.json.mget()` |
| `index.delete()` | `redis.del()` |
| `index.range()` | `redis.scan(cursor, { match: "movie:*" })` |
| `index.info()` | `index.describe()`, `index.count({})` |

## Copy the documents

```typescript
import { Search } from "@upstash/search";
import { Redis, s } from "@upstash/redis";

const source = Search.fromEnv().index("movies");
const redis = Redis.fromEnv();

const index = await redis.search.createIndex({
  name: "movies",
  prefix: "movie:",
  dataType: "json",
  schema: s.object({
    title: s.string(),
    overview: s.hybrid(), // searched by meaning
    genre: s.keyword(), // filtered on
    year: s.number("U64"), // filtered on
  }),
});

let cursor = "0";
do {
  const page = await source.range({ cursor, limit: 100 });
  const p = redis.pipeline();
  for (const doc of page.documents) {
    p.json.set(`movie:${doc.id}`, "$", { ...doc.content, ...doc.metadata });
  }
  if (page.documents.length > 0) await p.exec();
  cursor = page.nextCursor;
} while (cursor !== "");

await index.waitIndexing();
```

## Replace the search call

```typescript
// Before
await source.search({ query, limit: 5, filter: "genre = 'sci-fi'", semanticWeight: 0.75 });

// After
const scope = { genre: "sci-fi" };
await index.query({
  filter: {
    $rrf: {
      retrievers: [
        { $must: [{ $should: [{ title: query }, { overview: query }] }, scope] },
        { $ann: { field: "overview", query, weight: 3, filter: scope } },
      ],
    },
  },
  limit: 5,
});
```

- `$ann` searches one `HYBRID` field. To search several by meaning, add one `$ann` per field or store their text in one combined field.
- `$rrf` merges by rank, not by blending scores. `weight` shifts the balance the way `semanticWeight` did, but results will not rank identically, and scores are no longer 0 to 1. Drop any score threshold.
- The semantic side always returns `limit` documents, so a query that used to come back empty now returns the nearest ones.
