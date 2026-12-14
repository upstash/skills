# Local Development for Upstash Workflow

This documentation explains how to run Upstash Workflow locally using the QStash development server. It focuses on practical usage and TypeScript integration.

## Overview

Upstash Workflow uses Upstash QStash under the hood. During development you can:

- Use the **automatic dev server** by setting `QSTASH_DEV=true`. The SDK downloads the QStash CLI binary, spawns the server, and verifies signatures with its dev keys. No tokens or signing keys required.
- Run a **local QStash development server** manually via the CLI and wire credentials yourself.

---

## Automatic dev server (recommended)

Set `QSTASH_DEV=true` in your environment and that's it. Workflow's `serve()` endpoint and the `Client` both auto-detect it:

```
QSTASH_DEV=true
```

```ts
// app/api/workflow/route.ts
import { serve } from "@upstash/workflow/nextjs";

export const { POST } = serve(async (context) => {
  await context.run("step-1", () => console.log("running locally"));
});
```

```ts
import { Client } from "@upstash/workflow";

const client = new Client({ token: process.env.QSTASH_TOKEN ?? "" });

await client.trigger({
  url: "http://localhost:3000/api/workflow",
});
```

When `QSTASH_DEV=true`:

- Calling `serve()` (any platform adapter) starts the dev server right away, so it is up before the first trigger.
- The underlying `@upstash/qstash` client downloads the QStash CLI binary on first use, spawns the dev server on port `8080` (override via `QSTASH_DEV_PORT`), and reuses an already-running server on that port instead of spawning a duplicate.
- `serve()` builds a dev-mode `Receiver` internally, so signature verification works against the dev server's deterministic signing keys with no real credentials.
- It's a no-op in production (`NODE_ENV=production`), during `next build`, and in browser/edge runtimes.

**Next.js edge routes:** the edge runtime cannot spawn child processes. If your workflow route runs on the Edge Runtime, call `registerQStashDev()` from `instrumentation.ts` so the binary starts at Next.js boot:

```ts
// instrumentation.ts
import { registerQStashDev } from "@upstash/qstash/nextjs";

export function register() {
  registerQStashDev();
}
```

See the [QStash Local Development skill](../../upstash-qstash-js/fundamentals/local-development.md) for the full reference, including pitfalls and CLI options.

---

## 1. Start the QStash Local Development Server

Prefer the automatic flow above: it needs no credentials in the env file. To run the dev server yourself, start the CLI in the background with its output going to a log file, then copy its `QSTASH_*` lines into `.env`:

```bash
npx @upstash/qstash-cli dev > .qstash-dev.log 2>&1 &
sleep 5
grep -E '^QSTASH_[A-Z_]+=' .qstash-dev.log >> .env
```

That adds `QSTASH_URL` (default `http://127.0.0.1:8080`), `QSTASH_TOKEN`, `QSTASH_CURRENT_SIGNING_KEY` and `QSTASH_NEXT_SIGNING_KEY`, so the workflow client uses the local environment. These are local dev values, not your account's keys. Add `.qstash-dev.log` to `.gitignore`, and tell the user the dev server is running and that its values are in `.env`.

---

## 2. Set Local Environment Variables

After the step above, `.env` has:

```
QSTASH_URL="http://127.0.0.1:8080"
QSTASH_TOKEN="<token-from-cli>"
QSTASH_CURRENT_SIGNING_KEY="<cur-key>"
QSTASH_NEXT_SIGNING_KEY="<next-key>"
```

These ensure all workflow requests are routed locally.

---

## 3. Trigger Workflows Using Local URLs

A common pattern is determining the base URL dynamically based on environment variables. Below is an example that demonstrates:

- Local development (localhost)
- Production deployments (auto-detected env)

```ts
import { Client } from "@upstash/workflow";

const client = new Client({ token: process.env.QSTASH_TOKEN! });

// In production, Vercel sets VERCEL_URL. Otherwise use localhost.
const BASE_URL = process.env.VERCEL_URL
  ? `https://${process.env.VERCEL_URL}`
  : `http://localhost:3000`;

// Trigger a workflow with retries
const { workflowRunId } = await client.trigger({
  url: `${BASE_URL}/api/workflow`, // Local or production
  retries: 3, // Optional retry logic
});

console.log("Workflow run:", workflowRunId);
```

**Common mistakes:**

- Forgetting to include the full URL including `http://` or `https://`.
- Using a production URL while the local QStash server is running.
- Missing environment variables.

---

## Summary

- Start QStash locally with `qstash-cli dev`, output to a log file.
- Copy the generated environment variables into `.env`.
- Use local URLs in TypeScript clients while developing. Develop against the local dev server rather than tunneling a local app to production QStash.

This setup ensures fast workflow iteration without deploying your app.
