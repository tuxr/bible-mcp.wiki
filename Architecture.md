# Architecture

This document explains the design decisions and technology choices behind Bible MCP.

## System Overview

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        Cloudflare Edge Network                               │
│                                                                              │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐    ┌───────────┐  │
│  │  Claude.ai   │───▶│  Bible MCP   │───▶│  Bible API   │───▶│    D1     │  │
│  │  / ChatGPT   │    │   Worker     │    │   Worker     │    │  SQLite   │  │
│  └──────────────┘    └──────────────┘    └──────────────┘    └───────────┘  │
│         │                   │                   │                           │
│         │    MCP Protocol   │   Service Binding │                           │
│         │    (SSE/HTTP)     │    or HTTPS       │                           │
└─────────────────────────────────────────────────────────────────────────────┘
```

## Why Cloudflare Workers?

**Considered alternatives:** Vercel Edge Functions, AWS Lambda, traditional VPS

**Chose Workers because:**

1. **Edge deployment** - Runs in 300+ locations, <50ms latency globally
2. **Free tier** - 100,000 requests/day, sufficient for public MCP server
3. **Service bindings** - Direct worker-to-worker calls without network hop
4. **Simple deployment** - `wrangler deploy` handles everything

**Trade-offs accepted:**
- 10ms CPU limit per request (plenty for proxying API calls)
- No persistent connections (SSE handled by `agents` package)
- Single file architecture (keeps things simple)

## Connection Modes

Bible MCP can connect to the Bible API in two ways:

### Option 1: Service Binding (Same Account)

```toml
# wrangler.toml
[[services]]
binding = "BIBLE_API"
service = "bible-api"
```

**Advantages:**
- No network hop between workers
- Lower latency (~5-10ms faster)
- No public internet traversal

**How it works:**
```typescript
if (envBindings.BIBLE_API) {
  // Direct worker-to-worker call
  response = await envBindings.BIBLE_API.fetch(`https://internal/v1${path}`);
}
```

### Option 2: Self-Hosted HTTP API (Cross-Account or Local Dev)

```toml
# wrangler.toml
[vars]
BIBLE_API_URL = "https://your-bible-api.example.com"
```

For local development (`npm run dev:local`), `[env.dev.vars]` sets `BIBLE_API_URL = "http://localhost:8787"`.

**How it works:**
```typescript
const baseUrl = (env.BIBLE_API_URL || DEFAULT_BIBLE_API_URL).replace(/\/+$/, "");
response = await fetch(`${baseUrl}/v1${path}`);
```

### Auto-Detection, Isolate LRU Caching, and Request Coalescing

`src/index.ts` caches one `FetchApi` instance per `env` identity in a `WeakMap` (never capturing a global module-level `env`). Inside `src/api-client.ts`, `createFetchApi(env)` automatically selects `env.BIBLE_API` (Service Binding) or `env.BIBLE_API_URL` (HTTP) and applies:

- **Bounded in-isolate LRU caches**: `/translations` and `/books` (max 16), immutable `/verses/`, `/chapters/`, and `/lexicon` responses (max 128), and `/search?` responses (max 64, 5-minute TTL).
- **In-flight request deduplication**: concurrent calls for the same cacheable path share a single upstream request.
- **No caching of `/random` or error responses**.
- **Bounded 429 retry/backoff** respecting `Retry-After`.

## MCP Protocol Handling

The server uses the `agents` package from Cloudflare to handle Streamable HTTP MCP transport. A fresh `McpServer` instance is created per request (required by SDK 1.26.0+), while all Zod schemas, annotations, and static metadata are hoisted to module scope in `src/mcp-server.ts` so per-request overhead is negligible:

```typescript
import { McpServer } from "@modelcontextprotocol/sdk/server/mcp.js";
import { createMcpHandler } from "agents/mcp";

export function createServer(fetchApi: FetchApi) {
  const server = new McpServer({ name: "Bible MCP", version: SERVER_VERSION });
  // Register tools (with hoisted schemas & annotations), prompts, and app resource...
  return server;
}
```

## Routing Design

```typescript
const SERVER_INFO_JSON = JSON.stringify(SERVER_INFO, null, 2);

export default {
  async fetch(request: Request, env: BibleApiEnv, ctx: ExecutionContext) {
    const url = new URL(request.url);
    const path = url.pathname;

    if (path === "/favicon.svg" || path === "/favicon.ico") { ... }
    if (path === "/" || path === "") {
      return new Response(SERVER_INFO_JSON, { headers: { "Content-Type": "application/json", "Cache-Control": "public, max-age=3600" } });
    }
    if (path === "/mcp" || path.startsWith("/mcp/")) {
      const server = createServer(getFetchApi(env));
      return createMcpHandler(server)(request, env, ctx);
    }
    if (path === "/api" || path === "/connect") {
      return Response.redirect(`${url.origin}/mcp`, 301);
    }
    return new Response("Not Found", { status: 404 });
  },
};
```

## Tool Registration Pattern

All tools hoist their Zod input schemas to module scope and register via `server.registerTool()` with explicit `title` and MCP `annotations` (`readOnlyHint`, `destructiveHint`, `idempotentHint`, `openWorldHint`):

```typescript
server.registerTool(
  "tool_name",
  {
    title: "Human-Readable Title",
    description: "Description shown to AI",
    inputSchema: MY_TOOL_SCHEMA,
    annotations: READ_ONLY_IDEMPOTENT_ANNOTATIONS,
  },
  async ({ param }) => {
    const data = await fetchApi<ResponseType>(`/endpoint?param=${encodeURIComponent(param)}`);

    if (isError(data)) {
      return formatToolError(data);
    }

    return { content: [{ type: "text", text: formatResponse(data) }] };
  }
);
```

**Key aspects:**
- Hoisted Zod schemas avoid per-request schema allocation
- MCP `annotations` let clients safely auto-approve read-only calls
- Errors go through `formatToolError()` and return `isError: true`

## Input Normalization

Parameters use `z.preprocess` to handle case variations:

```typescript
// Translation: lowercase
translation: z.preprocess(
  (val) => (typeof val === "string" ? val.toLowerCase() : val),
  z.enum(["web", "kjv"]).default("web")
)

// Testament: uppercase
testament: z.preprocess(
  (val) => (typeof val === "string" ? val.toUpperCase() : val),
  z.enum(["OT", "NT", "AP"]).optional()
)
```

**Why preprocess?**
- Users might say "KJV" or "kjv" - both should work
- AI models may vary in casing
- Normalization before validation = better UX

## What We Didn't Build

Intentional omissions:

1. **Authentication** - Public MCP server, no API keys
2. **Rate limiting** - Relies on Cloudflare's protection
3. **Persistent state** - Stateless design, no database needed
4. **Multiple API backends** - Single Bible API source
5. **Response caching** - Bible API handles caching

## Performance Characteristics

Measured on production:

- **MCP handshake:** ~50-100ms
- **Tool call (service binding):** ~20-40ms
- **Tool call (public API):** ~30-60ms
- **Interactive UI load:** ~100-200ms

Most latency is network, not computation.
