# MCP Apps

A successful `read_bible` call includes passage text for every client. Hosts with
MCP Apps support can also display the interactive Bible Reader. Its HTML
comes from the MCP resource `ui://bible/reader.html`.

## Follow a passage into the reader

The [server factory](https://github.com/tuxr/bible-mcp/blob/main/src/mcp-server.ts)
registers the tool with `registerAppTool` and the resource with
`registerAppResource` from `@modelcontextprotocol/ext-apps/server`.
Keep `_meta.ui.resourceUri` on the tool aligned with the resource URI.
The resource returns `BIBLE_READER_HTML` using the SDK's `RESOURCE_MIME_TYPE`.

Try the [tested Hebrew example](https://github.com/tuxr/bible-mcp/blob/main/src/mcp-handlers.test.ts)
with a connected SDK client.

```ts
await client.callTool({
  name: "read_bible",
  arguments: { reference: "Genesis 1:1", translation: "wlc" }
})
```

Expect readable text in `content` and a `structuredContent` payload with
`viewType` set to `verses`, `language` to `he` and `direction` to `rtl`.
A whole chapter such as Genesis 1 uses the `chapter` view and supplies
navigation. Lists and ranges use the verse view, with chapter context
taken from the first verse. Preserve speaker segments when present and
fall back to verse text when absent.

## Keep navigation reliable

[The reader](https://github.com/tuxr/bible-mcp/blob/main/src/bible-reader-html.ts)
receives the initial result through `app.ontoolresult`. It uses
`app.callServerTool` to open another passage or edition with `read_bible`.
It fills its menus from the `structuredContent` of `list_books` and
`list_translations`, never from their text. Keep the reader's helpers in
sync with that format.

- Accept only the latest navigation result. Choosing the visible edition
  again cancels a pending switch.
- Keep the current passage and edition on screen until the new verses
  pass validation. Handle both rejected calls and resolved results with
  `isError`. Offer Retry for transient failures and explain when a passage
  is unavailable in the chosen edition.
- Respect explicit text direction. The
  [translation helpers](https://github.com/tuxr/bible-mcp/blob/main/src/translation-utils.ts)
  handle missing direction metadata and include the browser helpers.

## Review a reader change

Use `textContent` for data. Where markup is assembled, escape ampersands,
angle brackets and both quote characters with `escapeHtml`. Use
`findByDataset` for comparisons with untrusted values. Bound chapter
counts before creating controls. Keep the content security policy shared
between the tool and resource. It allows the Google Fonts assets. The
browser SDK is bundled into the page. Scripture requests go through the
host.

Run the [reader tests](https://github.com/tuxr/bible-mcp/blob/main/src/bible-reader-html.test.ts)
and [translation tests](https://github.com/tuxr/bible-mcp/blob/main/src/translation-utils.test.ts)
from the repository root.

```sh
node --experimental-strip-types --test src/bible-reader-html.test.ts src/translation-utils.test.ts
```

In an Apps host, switch from WLC to WEB and check that the text returns
to left-to-right. Try a chapter turn by keyboard and open the book picker
by touch. Verify that touch browsing keeps the keyboard down until the
reader chooses to type. Check both themes, reduced motion and the
non-color cue for speaker text.

[Adding tools](https://github.com/tuxr/bible-mcp/wiki/Adding-Tools) ·
[Client setup](https://github.com/tuxr/bible-mcp/wiki/Client-Setup) ·
[Architecture](https://github.com/tuxr/bible-mcp/wiki/Architecture)
