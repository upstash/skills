# Local Development

Use the QStash dev server to test publishing and signature verification end-to-end on your machine — no public tunnel, no real QStash account, no real signing keys.

## Automatic dev server (recommended)

Pass `devMode: true` to the `Client` (and the matching verifier). The SDK will download the QStash CLI binary, start it, and wire credentials for you.

```typescript
import { Client } from "@upstash/qstash";

const client = new Client({ devMode: true });

await client.publishJSON({
  url: "https://example.com/webhook",
  body: { hello: "world" },
});
```

When `devMode` is on:

- The SDK downloads the latest `qstash` binary on first use, caches it under the OS cache directory, and reuses it across projects.
- Spawns the dev server on port `8080` (override via `QSTASH_DEV_PORT`).
- Reuses an already-running server on the configured port instead of spawning a duplicate.
- Injects deterministic dev `baseUrl`, `token`, and signing keys. **Any explicit `token` / `baseUrl` / signing keys you pass are ignored** (a warning is printed). To use real credentials, set `devMode: false`.
- Forwards dev server logs to stdout/stderr with a dim `[QStash CLI]` prefix.
- No-ops in production (`NODE_ENV=production`) and during `next build`. Browser, edge and Cloudflare Workers runtimes cannot spawn the server; they only check that it is reachable.
- Binaries exist for macOS, Linux and Windows.

When credentials are missing on Node.js or Bun outside production, the SDK's warnings and errors (`new Client()`, `Client.fromEnv()`, `Receiver.verify`, the `verifySignature*` wrappers) point to dev mode. Setting `QSTASH_DEV=true` is enough to get past them locally.

### Environment variable

Instead of hard-coding `devMode: true`, leave the option unset and toggle via env:

```bash
QSTASH_DEV=true       # or "1"
QSTASH_DEV_PORT=8080  # optional, default 8080
```

The resolution order is: explicit `devMode` boolean > `QSTASH_DEV` env var > off. Use this so production code never accidentally turns the dev server on.

### Verifying signatures in dev

The receiving side also needs `devMode: true` so it verifies against the dev server's deterministic signing keys instead of your real ones.

```typescript
import { Receiver } from "@upstash/qstash";

const receiver = new Receiver({ devMode: true });

await receiver.verify({
  signature: request.headers.get("upstash-signature")!,
  body: await request.text(),
});
```

The framework wrappers accept the same flag: `verifySignature`, `verifySignatureEdge` and `verifySignatureAppRouter` (`@upstash/qstash/nextjs`), `verifySignatureH3` (`/h3`), `verifySignatureNuxt` (`/nuxt`), `verifySignatureSvelte` (`/svelte`) and `verifySignatureSolidjs` (`/solidjs`). With `QSTASH_DEV=true` they need neither the flag nor signing keys.

```typescript
// app/api/webhook/route.ts
import { verifySignatureAppRouter } from "@upstash/qstash/nextjs";

export const POST = verifySignatureAppRouter(
  async (request) => new Response("ok"),
  { devMode: true }
);
```

### Starting the server up front

The server normally starts when a `Client` is constructed or sends a request. To start it earlier (a script, a test setup, or Next.js startup), call `startDevServer()`. It only acts when `QSTASH_DEV` is `true` or `1`, is a no-op in production and during `next build`, and never throws (it logs a `[QStash Dev]` warning if the server cannot start).

Edge runtimes cannot spawn child processes. If a route in the Edge Runtime is the first thing to use QStash, the SDK can only check whether the server is reachable. Start it from `instrumentation.ts` so it is up before any request:

```typescript
// instrumentation.ts
import { startDevServer } from "@upstash/qstash";

export async function register() {
  await startDevServer();
}
```

`registerQStashDev` from `@upstash/qstash/nextjs` is a deprecated alias of `startDevServer`. It no longer forces dev mode on, so it also needs `QSTASH_DEV=true`.

### Common pitfalls

- **Passing `token` alongside `devMode: true`** — the explicit token is ignored and you get a console warning. Drop the `token` field, or set `devMode: false` to use it.
- **Hitting build-time errors in `next build`** — if a route module is evaluated at build time and instantiates the `Client`, mark the route `export const dynamic = "force-dynamic"` so it isn't pre-rendered.
- **Port 8080 already in use** — the SDK errors with a clear message; either stop the other process or set `QSTASH_DEV_PORT` to a free port (matched on both client and receiver sides).
- **Calling QStash from an edge route without `instrumentation.ts`** — the edge runtime can't spawn the binary. Either move the call to a Node-runtime route or call `startDevServer()` as shown above.

## Manual dev server

If the automatic flow can't be used (non-Node runtime, CI without internet, custom binary), start the CLI in the background with its output going to a log file, then copy its `QSTASH_*` lines into the env file:

```bash
npx @upstash/qstash-cli dev > .qstash-dev.log 2>&1 &
sleep 5
grep -E '^QSTASH_[A-Z_]+=' .qstash-dev.log >> .env
```

That adds `QSTASH_URL`, `QSTASH_TOKEN`, `QSTASH_CURRENT_SIGNING_KEY` and `QSTASH_NEXT_SIGNING_KEY`. These are local dev values, not your account's keys. Add `.qstash-dev.log` to `.gitignore`, and tell the user the dev server is running and that its values are in `.env`. Then read them from the environment and **leave `devMode` unset/false**:

```typescript
const client = Client.fromEnv(); // QSTASH_URL and QSTASH_TOKEN from the env file
```

See the [Local Development docs](https://upstash.com/docs/qstash/howto/local-development) for the full list of test users and CLI options.
