# 9Router — Self-Hosted AI Model Router

**Route requests to the best/cheapest LLM with zero-code config.**

9Router acts as an OpenAI-compatible proxy (`/v1/chat/completions`) that sits between your app and multiple LLM providers. It auto-routes each request to the cheapest model that meets quality requirements, handles retries, and tracks usage — all configured from a web dashboard.

## Features

⚡ **Route by Budget Tier** — Assign models to "cheap", "smart", "mini" tiers; route requests with `prompt_budget` header  
🔄 **Automatic Failover** — Dead provider? Auto-retries on next available model for that tier  
📊 **Usage Dashboard** — Per-model cost, token count, latency, success rate — real-time  
🔐 **JWT Authentication** — Protected dashboard + API access with configurable passwords  
🧰 **OpenAI-Compatible API** — Drop-in replacement: your app calls `http://localhost:20128/v1` instead of OpenAI  
💾 **SQLite Storage** — All config/usage data in `~/.9router/db/`, zero external deps  
🖥️ **Web Dashboard** — Modern React UI for managing providers, models, tiers, and viewing analytics  
🔌 **Multi-Provider** — OpenAI, Anthropic, Google, OpenRouter, Groq, DeepSeek, custom endpoints

## Requirements

- **Node.js >= 18.0.0**
- Linux / macOS / Windows
- ~100MB disk (runtime deps auto-installed on first run)

## Quick Install

```bash
npm install -g 9router
```

Or via Docker:

```bash
docker pull decocua/9router:latest
docker run -d --name 9router -p 20128:20128 -v 9router-data:/app/data decocua/9router:latest
```

## First Launch

```bash
# Run directly (opens dashboard at http://localhost:20128)
9router

# Local-only (bind 127.0.0.1):
9router --host 127.0.0.1

# Custom port:
9router --port 8080
```

On first run, 9Router generates:
- `~/.9router/jwt-secret` — JWT signing key
- `~/.9router/db/` — SQLite database
- `~/.9router/runtime/` — Native dependencies (sql.js, better-sqlite3)
- `~/.9router/config.json` — Default configuration

Open **http://localhost:20128/dashboard** to configure.

## Setup Models (Step-by-Step)

### 1. Add Providers

From the dashboard: **Settings → Providers → Add Provider**

Example — adding OpenRouter:
```
Name: OpenRouter
Type: openai-compatible
Base URL: https://openrouter.ai/api/v1
API Key: sk-or-v1-...
Headers: {"HTTP-Referer": "https://yourdomain.com", "X-Title": "9Router"}
```

Providers supported out of the box:
| Provider | Type | Base URL |
|----------|------|----------|
| OpenAI | `openai` | `https://api.openai.com/v1` |
| Anthropic | `anthropic` | `https://api.anthropic.com/v1` |
| Google AI | `google` | `https://generativelanguage.googleapis.com/v1beta` |
| OpenRouter | `openai-compatible` | `https://openrouter.ai/api/v1` |
| Groq | `openai-compatible` | `https://api.groq.com/openai/v1` |
| DeepSeek | `openai-compatible` | `https://api.deepseek.com/v1` |
| Custom | `openai-compatible` | Any OpenAI-compatible endpoint |

### 2. Add Models

From the dashboard: **Settings → Models → Add Model**

Each model belongs to a provider and a budget tier:

| Tier | Use Case | Example Models |
|------|----------|---------------|
| **cheap** | Simple queries, high volume | `gpt-4o-mini`, `claude-haiku`, `gemini-flash` |
| **smart** | Complex reasoning | `gpt-4o`, `claude-sonnet-4`, `deepseek-v3` |
| **mini** | Edge/tiny tasks | `gemini-2.0-flash-lite`, `llama-3.2-3b` |

Models within the same tier act as **fallbacks**: if one provider fails, the next is tried automatically.

### 3. Configure Tiers

From the dashboard: **Settings → Tiers**

Set `max_budget_usd_per_1k_tokens` for each tier to cap costs:
```
cheap:  $0.0003
smart:  $0.0030
mini:   $0.0001
```

### 4. Test

```bash
curl http://localhost:20128/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_JWT_TOKEN" \
  -d '{
    "model": "auto",
    "messages": [{"role": "user", "content": "Hello"}],
    "prompt_budget": "cheap"
  }'
```

## API Reference

### Chat Completion

```
POST /v1/chat/completions
```

Headers:
- `Authorization: Bearer <jwt_token>` (required)
- `prompt_budget: cheap|smart|mini` (optional — forces tier)

Body (OpenAI-compatible):
```json
{
  "model": "auto",
  "messages": [{"role": "user", "content": "..."}],
  "temperature": 0.7,
  "max_tokens": 1024
}
```

`model: "auto"` → 9Router picks best model in the tier.  
`model: "gpt-4o-mini"` → Routes to that specific model if configured.

### List Models

```
GET /v1/models
Authorization: Bearer <jwt_token>
```

Returns all configured models in OpenAI format.

### Health

```
GET /health
```

Returns `{"status": "ok", "version": "0.5.15"}`.

## Dashboard

Access at `http://localhost:20128/dashboard`.

| Tab | Shows |
|-----|-------|
| **Overview** | Total requests, cost today, avg latency |
| **Requests** | Live request log — model used, tokens, cost, success/fail |
| **Providers** | Add/remove/edit API providers |
| **Models** | Add/remove models, assign to providers/tiers |
| **Tiers** | Budget caps per tier |
| **Settings** | Password, port, host, JWT config |

### Dashboard Password

On first launch, set via env:
```bash
INITIAL_PASSWORD=mysecretpass 9router
```

Or config file (`~/.9router/config.json`):
```json
{
  "auth": {
    "password": "mysecretpass"
  }
}
```

## Remote Access

### SSH Tunnel (recommended)

```bash
ssh -L 20128:localhost:20128 user@your-vps
# Then open http://localhost:20128/dashboard on your machine
```

### Tailscale / VPN

Bind to `0.0.0.0` (default), access via tailnet IP:
```
http://100.x.x.x:20128/dashboard
```

⚠️ When bound to `0.0.0.0`, 9Router warns: *"Network-exposed: reachable at http://..."*. Always set a strong password.

### Reverse Proxy (Nginx)

```nginx
server {
    listen 443 ssl;
    server_name router.yourdomain.com;
    location / {
        proxy_pass http://127.0.0.1:20128;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

## Usage Analytics

Dashboard shows per-model stats:

| Metric | Description |
|--------|------------|
| Requests | Total calls to this model |
| Avg Latency | Mean response time (ms) |
| Success Rate | % of requests that completed |
| Tokens In/Out | Total prompt + completion tokens |
| Cost | Cumulative USD spend |

Data stored in `~/.9router/db/usage.db` (SQLite). Queryable directly:

```bash
sqlite3 ~/.9router/db/usage.db "SELECT model, COUNT(*), SUM(cost) FROM requests GROUP BY model"
```

## Troubleshooting

| Problem | Fix |
|---------|-----|
| Port 20128 in use | `9router --port 8080` |
| `npm ERR!` postinstall | Node >= 18 required; check `node --version` |
| Dashboard blank | Browser cache — try Incognito or `http://localhost:20128/dashboard` directly |
| `401 Unauthorized` | Check JWT token or password in `~/.9router/config.json` |
| Provider auth failed | Verify API key, check provider type matches actual API |
| Docker container exits | Bind `/app/data` volume for persistent config between restarts |

## Uninstall

```bash
npm uninstall -g 9router
rm -rf ~/.9router   # removes all config + data
```

Docker:
```bash
docker stop 9router && docker rm 9router
docker rmi decocua/9router:latest
```

## How It Works (Internals)

```
┌─────────┐     ┌──────────────┐     ┌──────────┐
│ Your App │────▶│  9Router     │────▶│ Provider │
│         │◀────│  (proxy)     │◀────│  (OpenAI) │
└─────────┘     └──────┬───────┘     └──────────┘
                       │
                 ┌─────▼─────┐
                 │  SQLite DB │
                 │ (usage+cfg)│
                 └───────────┘
```

1. Request hits `/v1/chat/completions`  
2. JWT validated → reads `prompt_budget` header  
3. Matches cheapest available model in that tier  
4. Transforms body to provider-specific format  
5. Sends to provider endpoint  
6. On failure → retries next model in same tier  
7. Logs cost, tokens, latency to SQLite  
8. Returns OpenAI-format response to client

## License

MIT — same as the upstream 9Router package (npm: `9router`, Docker: `decocua/9router`).

## Links

- npm: https://www.npmjs.com/package/9router
- Docker: https://hub.docker.com/r/decocua/9router
- GitHub (upstream): https://github.com/decolua/9router