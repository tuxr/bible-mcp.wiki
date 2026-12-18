# MCP Apps

MCP Apps render interactive HTML interfaces directly within Claude.ai. The `read_bible` tool demonstrates this pattern with a full-featured Bible reader.

## What is an MCP App?

Unlike regular tools that return text, MCP Apps return structured data plus an HTML interface that displays it interactively.

```
Regular Tool:
  Tool → Text Response → AI formats for user

MCP App:
  Tool → Structured Data + HTML UI → Interactive widget in chat
```

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                      Claude.ai                               │
│  ┌────────────────────────────────────────────────────────┐ │
│  │                   Chat Message                          │ │
│  │  ┌──────────────────────────────────────────────────┐  │ │
│  │  │              MCP App (iframe)                     │  │ │
│  │  │  ┌──────────┐  ┌─────────────────────────────┐   │  │ │
│  │  │  │ Menu     │  │ Content Area                │   │  │ │
│  │  │  │ Browse   │  │ Verses, navigation, etc.    │   │  │ │
│  │  │  └──────────┘  └─────────────────────────────┘   │  │ │
│  │  └──────────────────────────────────────────────────┘  │ │
│  └────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
```

## Key Components

### 1. Register the Tool

```typescript
import { registerAppTool, registerAppResource, RESOURCE_MIME_TYPE }
  from "@modelcontextprotocol/ext-apps/server";

const RESOURCE_URI = "ui://bible/reader.html";

registerAppTool(
  server,
  "read_bible",
  {
    title: "Bible Reader",
    description: "Interactive Bible reader with navigation. Supports comma-separated references.",
    inputSchema: {
      reference: z.string().describe("Bible reference - verse, range, chapter, or comma-separated (e.g., 'Romans 14:14, 22-23')"),
      translation: z.enum(["web", "kjv"]).optional(),
    },
    _meta: {
      ui: {
        resourceUri: RESOURCE_URI,
        csp: {
          resourceDomains: ["https://unpkg.com"],
          connectDomains: [],
        },
      },
    },
  },
  async ({ reference, translation }) => {
    const data = await fetchApi<VersesResponse>(...);

    return {
      content: [{ type: "text", text: "Fallback text" }],
      structuredContent: {
        reference: data.reference,
        verses: data.verses,
        translation: data.translation,
      },
    };
  }
);
```

### 2. Register the HTML Resource

```typescript
registerAppResource(
  server,
  "Bible Reader",
  RESOURCE_URI,
  { mimeType: RESOURCE_MIME_TYPE },
  async () => ({
    contents: [{
      uri: RESOURCE_URI,
      mimeType: RESOURCE_MIME_TYPE,
      text: BIBLE_READER_HTML,
    }],
  })
);
```

### 3. The HTML Interface

```html
<!DOCTYPE html>
<html>
<head>
  <meta name="color-scheme" content="dark light">
  <style>/* Styles */</style>
</head>
<body>
  <div id="app"></div>

  <script type="module">
    import { App } from "https://unpkg.com/@modelcontextprotocol/ext-apps@1.0.1/dist/src/app-with-deps.js";

    const app = new App({ name: "Bible Reader", version: "1.0.0" });

    app.ontoolresult = (result) => {
      // result.structuredContent contains the data
      renderContent(result.structuredContent);
    };

    await app.connect();
  </script>
</body>
</html>
```

## CSP Configuration

Content Security Policy controls what the app can load:

| Field | Purpose | Example |
|-------|---------|---------|
| `resourceDomains` | Scripts, styles, images, fonts | `["https://cdn.example.com"]` |
| `connectDomains` | fetch/XHR/WebSocket | `["https://api.example.com"]` |
| `frameDomains` | Nested iframes | `["https://embed.example.com"]` |

For `read_bible`:

```typescript
csp: {
  resourceDomains: ["https://unpkg.com"],  // ext-apps SDK
  connectDomains: [],  // No external API calls from UI
}
```

## Interactive Features

The Bible Reader demonstrates several patterns:

### Navigation

```javascript
async function loadReference(ref) {
  try {
    const result = await withRetry(() =>
      app.callServerTool("get_chapter", { book, chapter, translation })
    );
    renderContent(result.structuredContent);
  } catch (err) {
    showError(err);
  }
}
```

### Book Browser (Hamburger Menu)

```javascript
function renderBookList(books) {
  const byTestament = {
    OT: books.filter(b => b.testament === "OT"),
    NT: books.filter(b => b.testament === "NT"),
    AP: books.filter(b => b.testament === "AP"),
  };

  // Render expandable sections
}
```

### Translation Toggle

```javascript
function toggleTranslation() {
  currentTranslation = currentTranslation === "web" ? "kjv" : "web";
  loadReference(currentReference);
}
```

### Copy to Clipboard

```javascript
function copyVerses() {
  const text = formatVersesForCopy(verses, reference);
  navigator.clipboard.writeText(text);
  showCopiedFeedback();
}
```

## Cold Start Resilience

Workers can have brief cold starts. Use retry logic:

```javascript
async function withRetry(fn, retries = 1) {
  for (let i = 0; i <= retries; i++) {
    try {
      return await fn();
    } catch (err) {
      if (i < retries) {
        await new Promise(r => setTimeout(r, 500));
      } else {
        throw err;
      }
    }
  }
}
```

## XSS Prevention

Always use safe DOM methods with user/API data:

```javascript
// Safe - text content (never parsed as HTML)
element.textContent = apiData.text;

// Safe - create elements with DOM APIs
const div = document.createElement("div");
div.textContent = apiData.title;
container.appendChild(div);

// Safe - escape all 5 HTML special characters (including quotes for attribute contexts)
function escapeHtml(str) {
  return String(str ?? "")
    .replace(/&/g, "&amp;")
    .replace(/</g, "&lt;")
    .replace(/>/g, "&gt;")
    .replace(/"/g, "&quot;")
    .replace(/'/g, "&#39;");
}

// Safe - match dataset attributes without interpolating into CSS selectors
function findByDataset(container, selector, key, value) {
  for (const node of container.querySelectorAll(selector)) {
    if (node.dataset[key] === value) return node;
  }
  return null;
}

// Safe - event listeners (not inline handlers)
const button = document.createElement("button");
button.textContent = "Load";
button.addEventListener("click", () => loadData(param));
```

**Dangerous patterns to avoid:**

```javascript
// Never insert untrusted data directly into HTML
element.innerHTML = apiData.text;  // XSS risk!
element.innerHTML = '<button onclick="load(\'' + userInput + '\')">'; // XSS risk!
// Never use div.innerHTML as an attribute escaper (it does not escape quotes!)
// Never interpolate API strings into querySelector('[data-book="' + id + '"]')
```

## Accessibility

Add ARIA attributes for screen readers:

```html
<button aria-label="Open book menu">
  <svg aria-hidden="true">...</svg>
</button>

<div role="navigation" aria-label="Chapter navigation">
  <button aria-label="Previous chapter">←</button>
  <button aria-label="Next chapter">→</button>
</div>
```

Keyboard support:

```javascript
document.addEventListener("keydown", (e) => {
  if (e.key === "Escape") closeMenu();
});
```

## Cross-Browser Transparency

Safari handles iframe transparency differently. Add this meta tag:

```html
<meta name="color-scheme" content="dark light">
```

This prevents white backgrounds in transparent areas.

## Building a New App

### 1. Define the Data Structure

What data does your UI need?

```typescript
interface MyAppData {
  title: string;
  items: Array<{ id: string; name: string }>;
  metadata: { count: number };
}
```

### 2. Create the Tool

```typescript
const RESOURCE_URI = "ui://myapp/view.html";

registerAppTool(
  server,
  "my_app",
  {
    title: "My App",
    description: "Description",
    inputSchema: { param: z.string() },
    _meta: {
      ui: {
        resourceUri: RESOURCE_URI,
        csp: { resourceDomains: ["https://unpkg.com"] },
      },
    },
  },
  async ({ param }) => {
    const data = await fetchData(param);
    return {
      content: [{ type: "text", text: "Fallback" }],
      structuredContent: data,
    };
  }
);
```

### 3. Create the HTML

Build the UI using safe DOM methods:

```html
<!DOCTYPE html>
<html>
<head>
  <meta name="color-scheme" content="dark light">
  <style>
    body { font-family: system-ui; margin: 0; padding: 1rem; }
  </style>
</head>
<body>
  <div id="app">Loading...</div>

  <script type="module">
    import { App } from "https://unpkg.com/@modelcontextprotocol/ext-apps@1.0.1/dist/src/app-with-deps.js";

    const app = new App({ name: "My App", version: "1.0.0" });

    app.ontoolresult = (result) => {
      const data = result.structuredContent;
      const container = document.getElementById("app");
      container.replaceChildren();  // Clear safely

      const h1 = document.createElement("h1");
      h1.textContent = data.title;  // Safe: textContent
      container.appendChild(h1);

      const ul = document.createElement("ul");
      data.items.forEach(item => {
        const li = document.createElement("li");
        li.textContent = item.name;  // Safe: textContent
        ul.appendChild(li);
      });
      container.appendChild(ul);
    };

    await app.connect();
  </script>
</body>
</html>
```

### 4. Register the Resource

```typescript
registerAppResource(
  server,
  "My App View",
  RESOURCE_URI,
  { mimeType: RESOURCE_MIME_TYPE },
  async () => ({
    contents: [{
      uri: RESOURCE_URI,
      mimeType: RESOURCE_MIME_TYPE,
      text: MY_APP_HTML,
    }],
  })
);
```

## Checklist

- [ ] Tool returns `structuredContent` with all needed data
- [ ] HTML includes `<meta name="color-scheme" content="dark light">`
- [ ] CSP includes domains for all external resources
- [ ] All dynamic content uses safe DOM methods (textContent, createElement)
- [ ] No direct insertion of untrusted data into HTML
- [ ] Interactive elements have ARIA labels
- [ ] Retry logic handles cold starts
- [ ] Tested in both Claude.ai dark and light modes
