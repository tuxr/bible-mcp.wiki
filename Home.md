# Lucet Bible MCP

Use Lucet Bible from an AI assistant to read Scripture, compare translations
or follow a word through the original Greek and Hebrew. Add this server
over **Streamable HTTP**, with no API key.

```text
https://mcp.lucetbible.com/mcp
```

[Connect your client](https://github.com/tuxr/bible-mcp/wiki/Client-Setup) ·
[Browse tools and examples](https://tuxr.github.io/bible-mcp/) ·
[Read Lucet Bible](https://lucetbible.com)

## Try a question

| Ask your assistant | Tools to look for |
| --- | --- |
| “Show me Psalm 23 in the reader, then give me verse 4 as text.” | `read_bible`, `get_verse` |
| “Read John 3 in SBLGNT and show the Greek word tags.” | `get_chapter` |
| “Compare John 1:5 in WEB, BSB and KJV.” | `compare_translations` |
| “Find mercy in Psalms. Which verses relate to Psalm 51:1?” | `search_bible`, `get_cross_references` |
| “What does Strong’s G25 mean and where does John use it?” | `lookup_lexicon`, `find_word_occurrences` |
| “What translations can I read? Which books are in the Apocrypha?” | `list_translations`, `list_books` |
| “Pick a verse from Proverbs.” | `get_random_verse` |

Clients can expose three prompt templates, `daily-verse`, `study-passage` and
`topical-search`. The [interactive reader](https://github.com/tuxr/bible-mcp/wiki/MCP-Apps)
is optional. Text lookup works without it.

## Choose an edition

Use `web` for the default World English Bible, `kjv` for the King James
Version, or `bsb` for the Berean Standard Bible. WEB and KJV include the
Apocrypha. For tagged Hebrew, choose `wlc` in the Old Testament. For tagged
Greek, choose `sblgnt` or `tcgnt` in the New Testament.

[The README](https://github.com/tuxr/bible-mcp#tools) lists tool options,
defaults and data credits. [Server metadata](https://mcp.lucetbible.com/)
shows the current catalog.

## Contribute

- [Architecture](https://github.com/tuxr/bible-mcp/wiki/Architecture) follows a request through the Worker.
- [Adding tools](https://github.com/tuxr/bible-mcp/wiki/Adding-Tools) and [adding prompts](https://github.com/tuxr/bible-mcp/wiki/Adding-Prompts) cover registration and tests.
- [MCP Apps](https://github.com/tuxr/bible-mcp/wiki/MCP-Apps) explains how the reader works.
- [Deployment](https://github.com/tuxr/bible-mcp/wiki/Deployment) covers local development, release checks and troubleshooting.
