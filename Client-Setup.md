# Client Setup

Bible MCP works with any MCP-compatible client. This page covers setup instructions for each supported client.

## Claude.ai

Claude.ai connects directly to the remote MCP endpoint — no local setup required.

1. Go to **Settings → Connectors**
2. Click **"Add Connector"** and select **"MCP Server"**
3. Paste the URL: `https://bible-mcp.dws-cloud.com/mcp`
4. Click **"Add"**

## ChatGPT

ChatGPT also connects directly to the remote endpoint.

1. Go to **Settings → Apps & Connectors**
2. Click **"Add"** and select **"Connect an MCP Server"**
3. Paste the URL: `https://bible-mcp.dws-cloud.com/mcp`
4. Click **"Connect"**

## Raycast

Raycast only supports **stdio** transport, so it can't connect directly to a remote MCP server. The [`mcp-remote`](https://www.npmjs.com/package/mcp-remote) package bridges this gap by proxying the remote server through a local stdio process.

### Prerequisites

- [Node.js](https://nodejs.org) installed (`npx` must be in your PATH)

### Setup

1. Copy this JSON config:

```json
{
  "mcpServers": {
    "bible-mcp": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://bible-mcp.dws-cloud.com/mcp"]
    }
  }
}
```

2. Open Raycast and run the **"Install Server"** command — the form auto-populates from your clipboard
3. Use **@bible-mcp** in Raycast AI Chat

### Troubleshooting

- **`npx` not found:** Raycast needs `npx` in your default shell PATH. Find your path with `which npx` and use the full path in the config (e.g., `/usr/local/bin/npx`). Restart Raycast after PATH changes.
- **Slow first call:** The first invocation downloads `mcp-remote` via `npx`. Subsequent calls use the cached package.

## Other stdio-based Clients

Any MCP client that only supports stdio transport can use the same `mcp-remote` bridge approach shown in the Raycast section. Adapt the JSON config to your client's format.
