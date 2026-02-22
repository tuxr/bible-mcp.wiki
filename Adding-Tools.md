# Adding Tools

This guide walks through adding a new tool to Bible MCP.

> **Note:** All tool registrations go inside the `createServer()` factory function in `src/index.ts`. The server creates a fresh `McpServer` instance per request (required by SDK 1.26.0+).

## Tool Anatomy

Every tool has four parts:

```typescript
server.tool(
  "tool_name",           // 1. Unique identifier
  "Description",         // 2. What the AI sees
  { /* schema */ },      // 3. Zod parameter schema
  async (params) => { }  // 4. Handler function
);
```

## Step-by-Step Example

Let's add a hypothetical `get_book_info` tool that returns metadata about a book.

### 1. Define the Schema

```typescript
server.tool(
  "get_book_info",
  "Get detailed information about a Bible book including chapter count, testament, and description",
  {
    book: z.string().describe("Book name (e.g., 'Genesis', 'Romans', 'Jude')"),
  },
  async ({ book }) => {
    // Handler goes here
  }
);
```

**Schema tips:**
- Use `.describe()` on every parameter - the AI reads these
- Use `.optional()` for non-required parameters
- Use `.default()` to provide sensible defaults

### 2. Call the API

```typescript
async ({ book }) => {
  // URL-encode the book name for safety
  const encodedBook = encodeURIComponent(book);
  const data = await fetchApi<BooksResponse>(`/books?name=${encodedBook}`);

  // Check for errors
  if (isError(data)) {
    return {
      content: [{ type: "text", text: `Error: ${data.error}` }],
      isError: true,
    };
  }

  // Continue with valid data...
}
```

### 3. Format the Response

```typescript
// Find the matching book
const bookInfo = data.books.find(
  (b) => b.name.toLowerCase() === book.toLowerCase()
);

if (!bookInfo) {
  return {
    content: [{ type: "text", text: `Book not found: ${book}` }],
    isError: true,
  };
}

// Format for the AI
const response = [
  `**${bookInfo.name}**`,
  `Testament: ${bookInfo.testament === "OT" ? "Old Testament" : bookInfo.testament === "NT" ? "New Testament" : "Apocrypha"}`,
  `Chapters: ${bookInfo.chapters}`,
  `Abbreviation: ${bookInfo.id}`,
].join("\n");

return { content: [{ type: "text", text: response }] };
```

### 4. Complete Tool

```typescript
server.tool(
  "get_book_info",
  "Get detailed information about a Bible book including chapter count, testament, and description",
  {
    book: z.string().describe("Book name (e.g., 'Genesis', 'Romans', 'Jude')"),
  },
  async ({ book }) => {
    const encodedBook = encodeURIComponent(book);
    const data = await fetchApi<BooksResponse>(`/books`);

    if (isError(data)) {
      return {
        content: [{ type: "text", text: `Error: ${data.error}` }],
        isError: true,
      };
    }

    const bookInfo = data.books.find(
      (b) => b.name.toLowerCase() === book.toLowerCase()
    );

    if (!bookInfo) {
      return {
        content: [{ type: "text", text: `Book not found: ${book}` }],
        isError: true,
      };
    }

    const testament =
      bookInfo.testament === "OT" ? "Old Testament" :
      bookInfo.testament === "NT" ? "New Testament" : "Apocrypha";

    const response = [
      `**${bookInfo.name}**`,
      `Testament: ${testament}`,
      `Chapters: ${bookInfo.chapters}`,
      `Abbreviation: ${bookInfo.id}`,
    ].join("\n");

    return { content: [{ type: "text", text: response }] };
  }
);
```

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
