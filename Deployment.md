# Deployment

This guide covers deploying Bible MCP to Cloudflare Workers.

## Prerequisites

- Node.js 18+
- A Cloudflare account (free tier works)
- [Wrangler CLI](https://developers.cloudflare.com/workers/wrangler/install-and-update/) installed

## Quick Deploy

If you just want to run the MCP server using the hosted Bible API:

```bash
# Clone the repository
git clone https://github.com/tuxr/bible-mcp.git
cd bible-mcp

# Install dependencies
npm install

# Deploy to Cloudflare
npm run deploy
```

That's it! Your MCP server will be available at:
- `https://bible-mcp.<your-subdomain>.workers.dev/mcp`

## Configuration Options

### Option 1: Use the Hosted API (Recommended for Getting Started)

The simplest setup - uses the public Bible API.

**wrangler.toml:**
```toml
name = "bible-mcp"
main = "src/index.ts"
compatibility_date = "2025-01-28"
compatibility_flags = ["nodejs_compat"]

[vars]
BIBLE_API_URL = "https://bible-api.dws-cloud.com"
```

**Pros:**
- No additional setup required
- Works across Cloudflare accounts
- API is maintained and updated

**Cons:**
- Slight latency for external API call
- Dependent on external service

### Option 2: Service Binding (Same Account)

If you've deployed the [Bible API](https://github.com/tuxr/bible-api) to your own Cloudflare account, use a service binding for better performance.

**wrangler.toml:**
```toml
name = "bible-mcp"
main = "src/index.ts"
compatibility_date = "2025-01-28"
compatibility_flags = ["nodejs_compat"]

[[services]]
binding = "BIBLE_API"
service = "bible-api"  # Your Bible API worker name
```

**Pros:**
- No network hop between workers
- Lower latency (~5-10ms faster)
- No external dependencies

**Cons:**
- Requires deploying Bible API yourself
- Both workers must be in the same account

### Option 3: Fully Self-Hosted

Deploy both the MCP server and Bible API:

1. Deploy [Bible API](https://github.com/tuxr/bible-api) first
2. Configure service binding as shown above
3. Deploy Bible MCP

## Custom Domain

### Via Cloudflare Dashboard

1. Go to Workers & Pages → your worker
2. Click "Settings" → "Domains & Routes"
3. Add your custom domain
4. Update DNS to point to Cloudflare

### Via wrangler.toml

```toml
[[routes]]
pattern = "bible-mcp.yourdomain.com"
custom_domain = true
```

## Environment Variables

| Variable | Purpose | Default |
|----------|---------|---------|
| `BIBLE_API_URL` | Public API endpoint | `https://bible-api.dws-cloud.com` |

Set via wrangler.toml:
```toml
[vars]
BIBLE_API_URL = "https://your-api.example.com"
```

Or via Cloudflare dashboard:
1. Workers & Pages → your worker
2. Settings → Variables
3. Add variable

## Local Development

### Start Dev Server

```bash
npm run dev
```

Server runs at `http://localhost:8787/mcp`

### Test with MCP Inspector

```bash
npm run inspect
```

Enter `http://localhost:8787/mcp` in the inspector to test tools.

### Type Check

```bash
npx tsc --noEmit
```

### Note on Service Bindings

Service bindings only work when deployed. For local development with a service binding configured, you have two options:

1. **Use `--remote` flag:**
   ```bash
   wrangler dev --remote
   ```
   This runs your worker on Cloudflare's network with access to bindings.

2. **Temporarily use public API:**
   Comment out the service binding and add `BIBLE_API_URL` in wrangler.toml for local testing.

## Observability

Enable logging and metrics in wrangler.toml:

```toml
[observability]
enabled = true
```

View in Cloudflare dashboard:
1. Workers & Pages → your worker
2. Click "Logs" tab for real-time logs
3. Click "Metrics" tab for request analytics

## Troubleshooting

### "Service binding not found"

The service binding name must match exactly. Check:
- `binding = "BIBLE_API"` (code expects this name)
- `service = "your-worker-name"` (must match your deployed worker)

### Cold Start Timeouts

If the first request after idle times out:
- The MCP Apps include retry logic
- Consider using [Cloudflare Cron Triggers](https://developers.cloudflare.com/workers/configuration/cron-triggers/) to keep warm

### CORS Errors

The MCP protocol handles CORS automatically via the `agents` package. If you see CORS errors:
- Verify you're hitting the `/mcp` endpoint
- Check that the MCP client is correctly configured

### "Module not found" Errors

Ensure all dependencies are installed:
```bash
rm -rf node_modules
npm install
```

Check that `compatibility_flags = ["nodejs_compat"]` is set in wrangler.toml.

## Connecting Clients

### Claude.ai

1. Go to Settings → Connectors
2. Add MCP Server
3. Enter your worker URL: `https://your-worker.workers.dev/mcp`

### ChatGPT

1. Go to Settings → Apps & Connectors
2. Connect an MCP Server
3. Enter your worker URL

## Production Checklist

- [ ] Deployed to Cloudflare Workers
- [ ] Custom domain configured (optional)
- [ ] Observability enabled
- [ ] Tested all tools via MCP Inspector
- [ ] Tested connection from Claude.ai or ChatGPT
- [ ] Verified API connection (service binding or public)
