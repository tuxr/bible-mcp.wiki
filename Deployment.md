# Deployment

This guide covers deploying Bible MCP to Cloudflare Workers.

## Prerequisites

- Node.js 22+
- A Cloudflare account
- Your own deployed [Bible API](https://github.com/tuxr/bible-api) Worker (the author's production `bible-api` Worker is private / Service-Binding-only)

## Recommended Setup: Service Binding (Same Cloudflare Account)

Deploying both `bible-api` and `bible-mcp` to the same Cloudflare account lets them communicate directly over a **Service Binding** with zero public API exposure and zero extra network hop.

**`wrangler.toml`:**
```toml
name = "bible-mcp"
main = "src/index.ts"
compatibility_date = "2026-04-15"
compatibility_flags = ["nodejs_compat"]
upload_source_maps = true

workers_dev = false
preview_urls = true

[limits]
cpu_ms = 250

[observability]
enabled = true

[observability.logs]
enabled = true
head_sampling_rate = 0.1

[[routes]]
pattern = "bible-mcp.yourdomain.com"
custom_domain = true

[[services]]
binding = "BIBLE_API"
service = "bible-api"  # Your Bible API worker name
```

### Alternative: Self-Hosted HTTP API (Cross-Account)

If your `bible-api` runs in another account or behind a public hostname, remove the `[[services]]` block and set `BIBLE_API_URL`:

```toml
[vars]
BIBLE_API_URL = "https://your-bible-api.example.com"
```

## CI & Automatic Deployment

- **GitHub Actions CI** (`.github/workflows/ci.yml`) runs `npm ci`, `npm run typecheck`, and `npm test` on every PR and push to `main`.
- **Cloudflare Workers Builds** deploys `main` automatically on merge and generates Preview URLs for PRs (`preview_urls = true`, `workers_dev = false`).
- **Manual fallback**: `npm run deploy` (`wrangler deploy`).

## Local Development

Start `bible-api` locally on `http://localhost:8787`, then run:

```bash
npm ci
npm run dev:local   # uses [env.dev.vars] BIBLE_API_URL = "http://localhost:8787"
```

Run tests, coverage, and type checks before opening a PR:

```bash
npm run typecheck
npm test
npm run test:coverage
npx wrangler deploy --dry-run
```

Test interactively with MCP Inspector:

```bash
npm run inspect
```

## Observability & Troubleshooting

- Logs and metrics are viewable in Cloudflare Dashboard → Workers & Pages → `bible-mcp` → Logs / Metrics (`head_sampling_rate = 0.1`, source maps uploaded).
- **"Service binding not found"**: Confirm `binding = "BIBLE_API"` and `service = "<your-bible-api-worker-name>"` in `wrangler.toml`.
- **Rollback**: Restore the previous Worker version in Cloudflare Dashboard → Deployments or via `npx wrangler rollback`, then revert on `main`.
