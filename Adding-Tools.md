# Adding tools

Use a tool when the client needs data. Start with `get_verse` in
[the server factory](https://github.com/tuxr/bible-mcp/blob/main/src/mcp-server.ts)
for a single lookup or `search_bible` for filters and pagination.

## Define the contract

1. Give the tool a `snake_case` name, a title and a description that
   explains when to use it. Name any defaults and coverage limits.
2. Define the Zod input shape at module scope. Reuse `translationSchema`
   for edition IDs. Pick the appropriate testament filter since search
   also accepts `OT,NT`. Check constraints such as the combined offset
   and page size before making a request.
3. Inside `createServer(fetchApi)`, call `server.registerTool` with the
   name, metadata, `inputSchema`, annotations and handler. Use
   `READ_ONLY_IDEMPOTENT_ANNOTATIONS` for repeatable lookups. A random
   result uses `READ_ONLY_NON_IDEMPOTENT_ANNOTATIONS`.
4. Pass an encoded path and any query parameters to the injected
   [client](https://github.com/tuxr/bible-mcp/blob/main/src/api-client.ts).
   Use `encodeURIComponent` for path values and `URLSearchParams` for
   filters. On `isError(data)`, return `formatToolError` with the relevant
   context. On success, include a text block in `content`.

The [reader](https://github.com/tuxr/bible-mcp/wiki/MCP-Apps) parses the
text of `list_books` and `list_translations`. Update the corresponding
parser and fixtures whenever that format changes.

## Exercise the handler

The [handler tests](https://github.com/tuxr/bible-mcp/blob/main/src/mcp-handlers.test.ts)
use an in-memory SDK client. This example checks the public input shape.

```ts
await client.callTool({
  name: "get_verse",
  arguments: { reference: "John 3:16", translation: "KJV" }
})
```

The response should identify the King James Version and the outgoing
query should contain `translation=kjv`. Use
[`createRouteMockFetchApi`](https://github.com/tuxr/bible-mcp/blob/main/src/test-helpers.ts)
to inspect `requestedPaths`. Test that invalid input makes no request,
and cover a missing result, a 429 and the published annotations.

## Publish the name

Add the name to `SERVER_INFO.tools` in
[the Worker](https://github.com/tuxr/bible-mcp/blob/main/src/index.ts).
Update the [README](https://github.com/tuxr/bible-mcp/blob/main/README.md),
[public guide](https://github.com/tuxr/bible-mcp/blob/main/docs/index.html),
[plugin skill](https://github.com/tuxr/bible-mcp/blob/main/skills/scripture-lookup/SKILL.md)
and relevant wiki examples. Run `npm run typecheck` and `npm test` so the
[smoke test](https://github.com/tuxr/bible-mcp/blob/main/src/worker-smoke.test.ts)
compares the published catalog with SDK discovery.

[Architecture](https://github.com/tuxr/bible-mcp/wiki/Architecture) ·
[Adding prompts](https://github.com/tuxr/bible-mcp/wiki/Adding-Prompts)
