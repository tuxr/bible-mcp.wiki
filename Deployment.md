# Development and deployment

For everyday use, [connect to the hosted server](https://github.com/tuxr/bible-mcp/wiki/Client-Setup).
You can also work on this repository locally without a Cloudflare account
or access to the private scripture database.

## Inspect a local server

Install Node.js 22.13+ and npm. From the [MCP repository](https://github.com/tuxr/bible-mcp),
run these commands.

```sh
npm ci
npm run typecheck
npm test
npm run dev:local -- --local --port 8792
```

In a second terminal, run `curl -fsS http://127.0.0.1:8792/`. Check the tool
and prompt names. For the protocol itself, run `npm run inspect` and connect
over Streamable HTTP to `http://127.0.0.1:8792/mcp`. List tools and prompts,
then read the resource `ui://bible/reader.html`.

## Exercise scripture requests

Discovery and the test suite work on their own. To try a live lookup locally,
start a compatible scripture backend on `http://localhost:8787`. The `dev`
environment uses `BIBLE_API_URL`. To use another local port, pass the origin
without a version path.

```sh
npm run dev:local -- --local --port 8792 --var BIBLE_API_URL:http://127.0.0.1:8788
```

In Inspector, run `get_verse` with the following arguments.

```json
{ "reference": "John 3:16", "translation": "bsb" }
```

If discovery succeeds and this lookup fails, check the backend port, seed
and selected edition. Production scripture access is private. Neither the
MCP URL nor the Lucet Bible website is a REST backend for local development.

## Release as a maintainer

The [production Worker configuration](https://github.com/tuxr/bible-mcp/blob/main/wrangler.toml)
uses the `BIBLE_API` binding. It takes priority over the HTTP development
override. Production data and schema are managed separately.

Follow the [release checklist](https://github.com/tuxr/bible-mcp/blob/main/RUNBOOK.md)
for a dry run, review, merge, verification and rollback. Merging to `main`
deploys the Worker through Cloudflare Workers Builds. Check the actual
deployment and a known passage after release.

The [public guide](https://tuxr.github.io/bible-mcp/) is built from
[docs/index.html](https://github.com/tuxr/bible-mcp/blob/main/docs/index.html).
The wiki is a separate Git repository. Check both when the catalog changes.

[Architecture](https://github.com/tuxr/bible-mcp/wiki/Architecture) ·
[Wiki home](https://github.com/tuxr/bible-mcp/wiki)
