# Adding Prompts

MCP Prompts are user-invokable templates that appear in the Claude.ai prompt picker. Unlike tools (which the AI decides when to use), prompts are explicitly selected by users.

> **Note:** All prompt registrations go inside the `createServer()` factory function in `src/index.ts`. The server creates a fresh `McpServer` instance per request (required by SDK 1.26.0+).

## Prompt vs Tool

| Aspect | Tool | Prompt |
|--------|------|--------|
| Invoked by | AI (automatic) | User (manual selection) |
| Purpose | Fetch data, perform actions | Template a conversation |
| Parameters | Passed by AI | Filled in by user |
| Returns | Data for AI to process | Message for AI to respond to |

## Prompt Anatomy

```typescript
server.registerPrompt(
  "prompt-name",           // 1. Identifier (kebab-case)
  {
    title: "Display Title", // 2. What user sees in picker
    description: "...",     // 3. Explanation in picker
    argsSchema: { },        // 4. Parameters user provides
  },
  (args): GetPromptResult => ({
    messages: [{ }],        // 5. The prompt message(s)
  })
);
```

## Step-by-Step Example

Let's add a `verse-comparison` prompt that compares a verse across translations.

### 1. Define the Prompt

```typescript
import type { GetPromptResult } from "@modelcontextprotocol/sdk/types.js";

server.registerPrompt(
  "verse-comparison",
  {
    title: "Compare Translations",
    description: "Compare a verse across different Bible translations",
    argsSchema: {
      reference: z.string().describe("Bible reference (e.g., 'John 3:16')"),
    },
  },
  ({ reference }): GetPromptResult => ({
    messages: [
      {
        role: "user",
        content: {
          type: "text",
          text: `Compare ${reference} across the available translations (WEB and KJV).

For each translation:
1. Show the full verse text
2. Note any significant differences in wording
3. Explain how the translation choices affect meaning

Use the get_verse tool to fetch each translation.`,
        },
      },
    ],
  })
);
```

### 2. How It Works

1. User opens Claude.ai prompt picker
2. Selects "Compare Translations"
3. Enters a reference like "John 3:16"
4. Claude receives the expanded prompt
5. Claude uses `get_verse` tool to fetch both translations
6. Claude compares and explains differences

## Existing Prompts

Bible MCP includes three prompts:

### `daily-verse`

Random verse with reflection prompts.

```typescript
server.registerPrompt(
  "daily-verse",
  {
    title: "Daily Verse",
    description: "Get a random verse with reflection prompts",
    argsSchema: {
      testament: z.enum(["OT", "NT", "AP"]).optional()
        .describe("Optionally limit to Old Testament, New Testament, or Apocrypha"),
    },
  },
  ({ testament }): GetPromptResult => ({
    messages: [
      {
        role: "user",
        content: {
          type: "text",
          text: `Get a random verse${testament ? ` from the ${testament === "OT" ? "Old Testament" : testament === "NT" ? "New Testament" : "Apocrypha"}` : ""} and present it with:

1. The verse text prominently displayed
2. Brief historical/literary context
3. 2-3 reflection questions for personal application
4. A short prayer or meditation based on the verse

Use the get_random_verse tool, then format the response thoughtfully.`,
        },
      },
    ],
  })
);
```

### `study-passage`

Deep dive into a specific passage.

```typescript
server.registerPrompt(
  "study-passage",
  {
    title: "Study a Passage",
    description: "Deep dive into a Bible passage with context and analysis",
    argsSchema: {
      reference: z.string().describe("Bible reference to study"),
    },
  },
  ({ reference }): GetPromptResult => ({
    messages: [
      {
        role: "user",
        content: {
          type: "text",
          text: `Study ${reference} in depth. Please provide:

1. **The Text**: Fetch and display the passage using read_bible
2. **Context**: What comes before and after? What's the setting?
3. **Key Terms**: Important words or phrases and their meaning
4. **Cross-References**: Related passages that illuminate this text
5. **Application**: How might this apply to life today?

Take your time and be thorough.`,
        },
      },
    ],
  })
);
```

### `topical-search`

Find verses on a topic.

```typescript
server.registerPrompt(
  "topical-search",
  {
    title: "Topical Search",
    description: "Find and explore verses on a specific topic",
    argsSchema: {
      topic: z.string().describe("Topic to search for (e.g., 'forgiveness', 'hope')"),
    },
  },
  ({ topic }): GetPromptResult => ({
    messages: [
      {
        role: "user",
        content: {
          type: "text",
          text: `Search the Bible for verses about "${topic}".

1. Use search_bible to find relevant verses
2. Group the results by theme or book
3. Highlight 3-5 key verses with brief explanations
4. Suggest related topics to explore

Present the findings in an organized, readable format.`,
        },
      },
    ],
  })
);
```

## Best Practices

### Clear Instructions

Tell the AI exactly what to do:

```typescript
// Good
text: `Fetch John 3:16 using get_verse and explain its significance.`

// Vague
text: `Tell me about John 3:16.`
```

### Guide Tool Usage

Mention which tools to use:

```typescript
text: `Use the search_bible tool to find verses about ${topic},
then use get_verse to fetch the full context of the top 3 results.`
```

### Structure the Output

Request specific formatting:

```typescript
text: `Present the results as:
1. **Verse**: The text
2. **Context**: Brief background
3. **Meaning**: What it teaches`
```

### Handle Optional Parameters

```typescript
argsSchema: {
  reference: z.string().describe("Bible reference"),
  translation: z.enum(["web", "kjv"]).optional()
    .describe("Translation preference"),
},

// In the message:
text: `Fetch ${reference}${translation ? ` in ${translation.toUpperCase()}` : ""} and...`
```

## Testing Prompts

### Local Testing

1. Run `npm run dev`
2. Run `npm run inspect`
3. Connect to `http://localhost:8787/mcp`
4. Navigate to "Prompts" tab
5. Select your prompt and fill in arguments
6. See the expanded message

### Production Testing

1. Deploy with `npm run deploy`
2. Open Claude.ai with the MCP connector
3. Click the prompt picker (lightning bolt icon)
4. Select your prompt
5. Fill in the arguments
6. Verify the response

## Checklist

Before adding a new prompt:

- [ ] Is this better as a prompt than a tool? (User-initiated vs AI-initiated)
- [ ] Is the title clear and concise?
- [ ] Does the description explain the value?
- [ ] Are the instructions specific enough for good results?
- [ ] Have you mentioned which tools to use?
- [ ] Have you specified the output format?
- [ ] Have you tested with the MCP Inspector?
