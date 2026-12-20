# Architecture

Lucet Bible MCP is a public, read-only Cloudflare Worker. Clients use
Streamable HTTP at `https://mcp.lucetbible.com/mcp`. In production the
Worker gets scripture through the private `BIBLE_API` service binding.
There is no public Lucet REST endpoint.

## Follow a request

1. [The Worker entry point](https://github.com/tuxr/bible-mcp/blob/main/src/index.ts)
   serves the catalog at `GET /` and routes MCP traffic to `/mcp`. On
   MCP routes, `MCP_RATE_LIMITER` skips `OPTIONS` and checks other requests
   by client IP. A blocked request returns HTTP 429 with `Retry-After`.
2. `getMcpHandler(env)` reuses a stateless handler for each environment
   in a `WeakMap`. The SDK v2 factory passed to `createMcpHandler` from
   `agents/mcp/server` calls `createServer(fetchApi)` for each request.
   Each request gets a fresh `McpServer` from `@modelcontextprotocol/server`.
3. [The server factory](https://github.com/tuxr/bible-mcp/blob/main/src/mcp-server.ts)
   registers tools, prompts and the reader resource. Shared Zod schemas
   validate arguments before a tool calls its injected `fetchApi`.
4. [The scripture client](https://github.com/tuxr/bible-mcp/blob/main/src/api-client.ts)
   retrieves data. The tool formats a text response. The
   [interactive reader](https://github.com/tuxr/bible-mcp/wiki/MCP-Apps)
   also receives structured data.

## What can be shared

The handler keeps the scripture client alive across requests within an
isolate. Keep request details in the factory callback. It reads the client
IP from Cloudflare's `CF-Connecting-IP` and passes it to the client for
this request only.

The client keys bounded LRU caches by the full request path, including
query parameters. Metadata and passage content have separate caches.
Search results also expire by time. Random results and errors stay out of
the cache.

Concurrent requests for the same cacheable path share work. If that work
times out or hits an upstream rate limit, a waiting caller makes a fresh
request with its own options. The client retries a 429 only when the
upstream supplies a short, valid `Retry-After`. See the
[transport tests](https://github.com/tuxr/bible-mcp/blob/main/src/api-client.test.ts)
for retry, timeout and cache behavior.

## Check a change

[Local setup](https://github.com/tuxr/bible-mcp/blob/main/README.md#develop-locally)
covers discovery and development. The
[Worker smoke test](https://github.com/tuxr/bible-mcp/blob/main/src/worker-smoke.test.ts)
compares the root catalog with `tools/list` and `prompts/list` and reads
the HTML resource. Discovery works without scripture data. Verify the
production binding with a known passage from the [release runbook](https://github.com/tuxr/bible-mcp/blob/main/RUNBOOK.md).

[Adding tools](https://github.com/tuxr/bible-mcp/wiki/Adding-Tools) ·
[Adding prompts](https://github.com/tuxr/bible-mcp/wiki/Adding-Prompts) ·
[Deployment](https://github.com/tuxr/bible-mcp/wiki/Deployment)
