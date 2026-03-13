# Bible MCP Wiki

Welcome to the Bible MCP wiki! This documentation covers the internals for contributors and those interested in how the MCP server works.

## Pages

- **[Client Setup](Client-Setup)** - Setup instructions for Claude.ai, ChatGPT, Raycast, and other clients
- **[Architecture](Architecture)** - Design decisions and how the MCP server connects to the Bible API
- **[Adding Tools](Adding-Tools)** - Step-by-step guide to add a new tool
- **[Adding Prompts](Adding-Prompts)** - How to create MCP prompt templates
- **[MCP Apps](MCP-Apps)** - Building interactive UIs like the Bible Reader
- **[Deployment](Deployment)** - Cloudflare Workers setup and configuration

## Repository Structure

```
bible-mcp/
├── src/
│   └── index.ts          # All server code (tools, prompts, routing)
├── docs/                  # GitHub Pages documentation site
├── wrangler.toml          # Cloudflare Workers configuration
├── package.json           # Dependencies and scripts
└── tsconfig.json          # TypeScript configuration
```

## Quick Stats

- **7 tools** for verse lookup, search, and navigation
- **3 prompts** for daily devotion, study, and topical exploration
- **1 interactive app** (Bible Reader with book browser)
- **2 connection modes** (service binding or public API)

## Related Projects

- **[Bible API](https://github.com/tuxr/bible-api)** - The REST API that provides verse data
- **[MCP Specification](https://modelcontextprotocol.io)** - The Model Context Protocol standard
