# Lucet Bible MCP Wiki

Welcome to the Lucet Bible MCP wiki! This documentation covers the internals for contributors and self-hosters.

- **Live MCP Endpoint:** `https://mcp.lucetbible.com/mcp`
- **Web App:** [Lucet Bible](https://lucetbible.com)

## Pages

- **[Client Setup](Client-Setup)** - Setup instructions for Claude.ai, ChatGPT, Raycast, and other clients
- **[Architecture](Architecture)** - Design decisions, Service Binding architecture, isolate LRU caching, and MCP tool registration
- **[Adding Tools](Adding-Tools)** - Step-by-step guide to add a new tool with `registerTool()` and MCP annotations
- **[Adding Prompts](Adding-Prompts)** - How to create MCP prompt templates
- **[MCP Apps](MCP-Apps)** - Building interactive UIs like the Bible Reader
- **[Deployment](Deployment)** - Cloudflare Workers setup, CI, and configuration

## Repository Structure

```
bible-mcp/
├── src/
│   ├── index.ts              # Worker entry point, routes, pre-serialized SERVER_INFO, per-env WeakMap
│   ├── api-client.ts         # Service Binding / HTTP client, bounded LRU cache, in-flight dedup, 429 retry
│   ├── mcp-server.ts         # 9 tools (registerTool + annotations), 3 prompts, read_bible app resource
│   ├── bible-reader-html.ts  # Hardened interactive Bible Reader HTML/CSS/JS
│   ├── translation-utils.ts  # Shared translation & RTL utilities
│   └── *.test.ts             # Unit + MCP integration + executable XSS tests
├── .github/workflows/ci.yml  # GitHub Actions CI (typecheck + tests)
├── docs/                     # GitHub Pages documentation site
├── skills/scripture-lookup/  # Cursor / Agent Plugin skill
└── wrangler.toml             # Cloudflare Workers configuration
```

## Quick Stats

- **9 tools** — `read_bible`, `get_verse`, `get_chapter`, `compare_translations`, `search_bible`, `lookup_lexicon`, `list_books`, `list_translations`, `get_random_verse`
- **3 prompts** — `daily-verse`, `study-passage`, `topical-search`
- **6 translations** — `web`, `kjv`, `bsb`, `wlc` (Hebrew OT), `tcgnt` & `sblgnt` (Greek NT)
- **1 interactive app** — Lucet Bible Reader MCP App with book/chapter browser, red-letter segments, and RTL Hebrew support

## Related Projects

- **[Lucet Bible](https://lucetbible.com)** - The companion web Scripture reader
- **[Bible API](https://github.com/tuxr/bible-api)** - The private Cloudflare Worker REST API + D1 database backing Lucet Bible and Lucet Bible MCP
- **[MCP Specification](https://modelcontextprotocol.io)** - The Model Context Protocol standard
