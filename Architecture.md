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

### Option 2: Public API (Cross-Account)

```toml
# wrangler.toml
[vars]
BIBLE_API_URL = "https://bible-api.dws-cloud.com"
```

**Advantages:**
- Works across Cloudflare accounts
- Use the hosted API without deploying it yourself
- Simpler setup for getting started

**How it works:**
```typescript
const baseUrl = envBindings.BIBLE_API_URL || DEFAULT_BIBLE_API_URL;
response = await fetch(`${baseUrl}/v1${path}`);
```

### Auto-Detection

The `fetchApi<T>()` function automatically detects which mode to use:

```typescript
async function fetchApi<T>(path: string): Promise<T | ApiError> {
  const envBindings = env as unknown as Env;
  let response: Response;

  if (envBindings.BIBLE_API) {
    // Service binding available - use it
    response = await envBindings.BIBLE_API.fetch(`https://internal/v1${path}`);
  } else {
    // Fall back to public API
    const baseUrl = envBindings.BIBLE_API_URL || DEFAULT_BIBLE_API_URL;
    response = await fetch(`${baseUrl}/v1${path}`);
  }

  return response.json() as Promise<T | ApiError>;
}
```

## MCP Protocol Handling

The server uses the `agents` package from Cloudflare to handle MCP protocol. A new `McpServer` instance is created per request to prevent cross-client data leaks (required by SDK 1.26.0+):

```typescript
import { McpServer } from "@modelcontextprotocol/sdk/server/mcp.js";
import { createMcpHandler } from "agents/mcp";

function createServer() {
  const server = new McpServer({ name: "Bible MCP", version: "1.0.0" });
  // Register all tools and prompts on the server...
  return server;
}
```

**Why per-request instances?**
- SDK 1.26.0 enforces that a `McpServer` cannot be reused across requests
- In Workers, the module is long-lived across requests (V8 isolate reuse), so a global instance would share state between clients
- Tool/prompt registration is lightweight (no I/O), so per-request creation has negligible cost

**Why `agents` package?**
- Handles SSE (Server-Sent Events) transport
- Manages MCP message framing
- Works with Cloudflare Workers' request/response model

## Routing Design

```typescript
export default {
  async fetch(request: Request, env: object, ctx: ExecutionContext) {
    const url = new URL(request.url);
    const path = url.pathname;

    // Favicon
    if (path === "/favicon.svg" || path === "/favicon.ico") { ... }

    // Server info (JSON)
    if (path === "/" || path === "") { ... }

    // MCP protocol endpoint - new server instance per request
    if (path === "/mcp" || path.startsWith("/mcp/")) {
      const server = createServer();
      const mcpHandler = createMcpHandler(server);
      return mcpHandler(request, env, ctx);
    }

    // Redirects
    if (path === "/api" || path === "/connect") {
      return Response.redirect(`${url.origin}/mcp`, 301);
    }

    // 404
    return new Response("Not Found", { status: 404 });
  },
};
```

**Route decisions:**
- `/` returns JSON for programmatic discovery (like an API)
- `/mcp` is the actual MCP endpoint for Claude.ai/ChatGPT
- `/api` and `/connect` redirect to `/mcp` for discoverability
- Documentation lives on GitHub Pages (separate concern)

## Tool Registration Pattern

All tools follow this pattern:

```typescript
server.tool(
  "tool_name",
  "Description shown to AI",
  {
    param: z.string().describe("Parameter description"),
  },
  async ({ param }) => {
    const data = await fetchApi<ResponseType>(`/endpoint?param=${param}`);

    if (isError(data)) {
      return { content: [{ type: "text", text: `Error: ${data.error}` }], isError: true };
    }

    return { content: [{ type: "text", text: formatResponse(data) }] };
  }
);
```

**Key aspects:**
- Zod schemas define parameters with descriptions
- AI sees descriptions to understand usage
- Errors return `isError: true` for proper handling
- Response formatted as text content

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
