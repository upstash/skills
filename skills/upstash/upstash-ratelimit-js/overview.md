# Rate Limit TS SDK

## Bundled docs and source

Before writing or debugging SDK code, check `node_modules/@upstash/ratelimit/docs/` for bundled docs and `node_modules/@upstash/ratelimit/src/` for readable TypeScript source. Read and search the relevant files when present; otherwise use the references in this skill.

## Check the live account

The limit in code can be overridden by environment variables in the deployment. When Upstash MCP tools are in the session, `redis_run_command` with `SCAN` and `MATCH <prefix>:*` shows the limiter's live keys. For fixed and sliding windows the last part of a key is the window number, the current time divided by the window length, so it tells you the window in use.

## Quick Start
- Install the SDK and connect to Redis.
- Create a rate limiter and apply it to incoming operations.

Example:
```ts
import { Ratelimit } from "@upstash/ratelimit";
import { Redis } from "@upstash/redis";

const redis = new Redis({ url: "<url>", token: "<token>" });
const limiter = new Ratelimit({ redis, limiter: Ratelimit.slidingWindow(5, "10s") });

const { success } = await limiter.limit("user-id");
if (!success) {
  // throttled
}
```

## Other Skill Files
- **algorithms.md**: Describes all available rate‑limiting algorithms and how they behave.
- **pricing-cost.md**: Explains pricing, Redis cost implications, and operational considerations.
- **features.md**: Lists SDK features such as prefixes, custom keys, and behavioral options.
- **methods-getting-started.md**: Full method reference for the SDK's API and getting started guide.
- **traffic-protection.md**: Guidance on applying rate limiting for traffic shaping, abuse prevention, and protection patterns.
