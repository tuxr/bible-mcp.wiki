# Adding prompts

An MCP prompt turns a reader's arguments into a message for the conversation.
Clients that support prompts discover templates through `prompts/list` and
request a message through `prompts/get`. The client can then use
[tools](https://github.com/tuxr/bible-mcp/wiki/Adding-Tools) to retrieve
the requested scripture.

## Start with a working example

The [handler tests](https://github.com/tuxr/bible-mcp/blob/main/src/mcp-handlers.test.ts)
exercise `study-passage` through the SDK client.

```ts
const result = await client.getPrompt({
  name: "study-passage",
  arguments: { reference: "Romans 8:28-39", translation: "sblgnt" }
})
```

The first message asks to study Romans 8:28-39 in SBLGNT. It requests the
passage with verse numbers, its context, key themes, related passages and
questions for reflection. The template can render without fetching a verse.

## Register a template

1. Choose a `kebab-case` name. In
   [`mcp-server.ts`](https://github.com/tuxr/bible-mcp/blob/main/src/mcp-server.ts),
   define the Zod argument shape at module scope. Use descriptive string
   fields and reuse `translationSchema` and `testamentFilterSchema` where
   appropriate.
2. Inside `createServer(fetchApi)`, call `server.registerPrompt` with the
   name, title, description, `argsSchema` and callback. The SDK v2
   `GetPromptResult` type comes from `@modelcontextprotocol/server`.
3. Return a `messages` array with a `user` message and `text` content.
   State the task and the desired output. Include optional phrases only
   when supplied. See `daily-verse` for testament labels and
   `topical-search` for a request that guides tool use.

## Verify discovery and wording

Add the name to `SERVER_INFO.prompts` in
[`index.ts`](https://github.com/tuxr/bible-mcp/blob/main/src/index.ts) and
update the [README](https://github.com/tuxr/bible-mcp/blob/main/README.md),
[guide](https://github.com/tuxr/bible-mcp/blob/main/docs/index.html) and
relevant wiki examples. Test the rendered role and text with required
arguments only, then with optional filters. Check invalid input too.

Run `npm run typecheck` and `npm test`. The
[Worker smoke test](https://github.com/tuxr/bible-mcp/blob/main/src/worker-smoke.test.ts)
compares the advertised prompts with the names the SDK discovers.

[Architecture](https://github.com/tuxr/bible-mcp/wiki/Architecture) ·
[Client setup](https://github.com/tuxr/bible-mcp/wiki/Client-Setup)
