# Adding Tools

This guide walks through adding a new tool to Bible MCP.

> **Note:** All tool registrations go inside the `createServer()` factory function in `src/mcp-server.ts`, with Zod input schemas hoisted to module scope. The server creates a fresh `McpServer` instance per request (required by SDK 1.26.0+), while hoisted schemas keep per-request allocation minimal.

## Tool Anatomy

Register every tool with `server.registerTool()` and explicit `title` and MCP `annotations`:

```typescript
const TOOL_SCHEMA = {
  /* Zod parameter schema hoisted at module scope */
};

server.registerTool(
  "tool_name",
  {
    title: "Human-Readable Title",
    description: "What the AI sees",
    inputSchema: TOOL_SCHEMA,
    annotations: READ_ONLY_IDEMPOTENT_ANNOTATIONS,
  },
  async (params) => { }
);
```

## Step-by-Step Example

Let's add a hypothetical `get_book_info` tool that returns metadata about a book.

### 1. Hoist the Schema & Register the Tool

```typescript
const GET_BOOK_INFO_SCHEMA = {
  book: z.string().min(1).describe("Book name (e.g., 'Genesis', 'Romans', 'Jude')"),
};

server.registerTool(
  "get_book_info",
  {
    title: "Get Book Info",
    description: "Get detailed information about a Bible book including chapter count and testament",
    inputSchema: GET_BOOK_INFO_SCHEMA,
    annotations: READ_ONLY_IDEMPOTENT_ANNOTATIONS,
  },
  async ({ book }) => {
    const data = await fetchApi<Book[]>("/books");

    if (isError(data)) {
      return formatToolError(data);
    }

    const bookInfo = data.find(
      (b) => b.name.toLowerCase() === book.toLowerCase() || b.id.toLowerCase() === book.toLowerCase()
    );

    if (!bookInfo) {
      return formatToolError({ error: `Book not found: ${book}` });
    }

    const response = [
      `**${bookInfo.name}**`,
      `Testament: ${TESTAMENT_LABELS[bookInfo.testament] ?? bookInfo.testament}`,
      `Chapters: ${bookInfo.chapters}`,
      `Abbreviation: ${bookInfo.id}`,
    ].join("\n");

    return { content: [{ type: "text", text: response }] };
  }
);
```

### 2. Update `SERVER_INFO` and Tests

- Add the new tool name to `SERVER_INFO.tools` in `src/index.ts`.
- Add integration tests (including 429 rate-limit handling and annotation assertions) in `src/mcp-handlers.test.ts`.
- Run `npm run typecheck && npm test && npm run test:coverage`.

## Common Patterns

### Optional Parameters with Defaults

```typescript
{
  translation: z.preprocess(
    (val) => (typeof val === "string" ? val.toLowerCase() : val),
    z.enum(["web", "kjv"]).default("web").describe("Bible translation")
  ),
  limit: z.number().min(1).max(100).default(20).describe("Maximum results"),
}
```

### Enum Parameters

```typescript
{
  testament: z.preprocess(
    (val) => (typeof val === "string" ? val.toUpperCase() : val),
    z.enum(["OT", "NT", "AP"]).optional().describe("Filter by testament")
  ),
}
```

### Building Query Strings

```typescript
const params = new URLSearchParams();
params.append("q", query);
if (translation) params.append("translation", translation);
if (testament) params.append("testament", testament);
if (book) params.append("book", book);
params.append("limit", String(limit));

const data = await fetchApi<SearchResponse>(`/search?${params.toString()}`);
```

## Response Types

Define types for API responses:

```typescript
interface VerseData {
  book: string;
  book_name: string;
  chapter: number;
  verse: number;
  text: string;
}

interface VersesResponse {
  reference: string;
  translation: { id: string; name: string };
  verses: VerseData[];
  text: string;
}
```

## Error Handling

Always check for API errors:

```typescript
interface ApiError {
  error: string;
  status?: number;
}

function isError(data: unknown): data is ApiError {
  return (
    typeof data === "object" &&
    data !== null &&
    "error" in data &&
    typeof (data as ApiError).error === "string"
  );
}
```

Return errors with `isError: true`:

```typescript
if (isError(data)) {
  return {
    content: [{ type: "text", text: `Error: ${data.error}` }],
    isError: true,
  };
}
```

## Testing Your Tool

### 1. Type Check

```bash
npx tsc --noEmit
```

### 2. Local Testing

```bash
npm run dev
npm run inspect  # Opens MCP Inspector
```

In the inspector:
1. Connect to `http://localhost:8787/mcp`
2. Find your tool in the tools list
3. Test with various inputs

### 3. Deploy and Verify

```bash
npm run deploy
```

Test via Claude.ai by asking it to use your new tool.

## Checklist

Before adding a new tool:

- [ ] Does an existing tool already handle this use case?
- [ ] Is the tool name clear and follows the `verb_noun` pattern?
- [ ] Are all parameters documented with `.describe()`?
- [ ] Does the handler check for API errors?
- [ ] Is the response formatted clearly for AI consumption?
- [ ] Have you tested with the MCP Inspector?
