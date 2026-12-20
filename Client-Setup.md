# Connect Lucet Bible

Use **Lucet Bible** as the name, **Streamable HTTP** as the transport
and **no authentication**. Paste the complete address, including `/mcp`.

```text
https://mcp.lucetbible.com/mcp
```

After connecting, ask “Which translations does Lucet Bible offer?” and check
that the assistant calls `list_translations`. Try “Read John 1:5 in BSB” to
verify a passage lookup. Tool, prompt and interactive reader support varies by client.

## Claude

In **Customize → Connectors**, choose the option to add a custom connector.
Paste the URL and save. Enable the connector in your conversation.
[Claude connector help](https://support.claude.com/en/articles/11176164-use-connectors-to-extend-claude-s-capabilities)

## ChatGPT

On the web, open **Plugins** and use the plus menu to add a custom MCP
server. Enter the name and URL, review the permissions and connect.
If the option is missing, check your account and workspace permissions.
[OpenAI setup and permissions](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt)

## Raycast

Run **Install MCP Server**, select **HTTP**, enter the name and URL, and
install the server. Select Lucet Bible’s tools in AI Chat. If you used an
older bridge configuration, disable the duplicate entry.
[Raycast MCP manual](https://manual.raycast.com/ai/model-context-protocol)

## Cursor

For a project, merge this entry into `.cursor/mcp.json`. For all projects,
use `~/.cursor/mcp.json`. Keep any other servers already configured.

```json
{
  "mcpServers": {
    "bible": {
      "url": "https://mcp.lucetbible.com/mcp"
    }
  }
}
```

See [Cursor’s configuration guide](https://cursor.com/guides/coding-agent-mcp). If the
[Lucet Bible plugin](https://github.com/tuxr/bible-mcp#agent-plugin)
already supplies the server, skip the manual entry.

## Other clients and troubleshooting

- Choose remote HTTP when available. A client limited to standard input and
  output needs a local bridge such as [mcp-remote](https://www.npmjs.com/package/mcp-remote).
- Opening the address in a browser does not initiate a session. Use the
  [server root](https://mcp.lucetbible.com/) for metadata and `/mcp` in your client.
- If a client shows an old tool list, refresh or reconnect it. Check
  [the current tools](https://github.com/tuxr/bible-mcp#tools).
- For text-only clients, use `get_verse` or `get_chapter`. For a missing
  passage, check the edition and testament. Hebrew WLC has no John 3.
- If you hit a rate limit, wait for the server's `Retry-After` interval
  before trying again.

[More examples](https://github.com/tuxr/bible-mcp/wiki) ·
[Interactive reader](https://github.com/tuxr/bible-mcp/wiki/MCP-Apps)
