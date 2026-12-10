# Upstash Redis for Antigravity

Connects Antigravity to your Upstash account and teaches it every Upstash SDK.

## What it installs

- **The Upstash MCP server** (`https://mcp.upstash.com/mcp`). Create, inspect and manage Redis databases, Vector and Search indexes, QStash schedules and messages, Workflow runs, Blob buckets and Box sandboxes, and run Redis commands.
- **Agent skills** for Redis, Ratelimit, QStash, Workflow, Vector, Search, Box, Blob and the Upstash CLI, plus Redis best practices. The agent loads the one it needs when you work with that SDK.

## Sign in

The MCP server uses OAuth. After installing, open **Agent Settings → MCP Servers** and click **Authenticate** next to `upstash_upstash`. Sign in to Upstash in the browser and approve the consent screen. No API key is needed.

## Try

- List my Upstash databases and show their usage stats.
- Add caching to this route with Upstash Redis.
- Run this background job through QStash on a cron schedule.

## Links

- Docs: https://upstash.com/docs
- Source: https://github.com/upstash/skills
