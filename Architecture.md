# Architecture

## Services

| Service | Role | Tier |
|---------|------|------|
| Cloudflare DNS | Nameservers for seanmh.com | Free |
| Cloudflare Pages (x10) | Independent static hosting for every visual version, Blueprint, Travel, and Films | Free (unlimited bandwidth, 500 builds/mo per project) |
| Cloudflare Workers | Edge routing, version assignment, `/api/ask`, `/api/score` | Free (100k requests/day) |
| Cloudflare Email Routing | Email forwarding for @seanmh.com | Free |
| Workers KV | `ASK_RL` namespace: rate limiting, `/api/ask` server context, `/api/score` leaderboard | Free tier |
| Anthropic API | Optional terminal `ask` answers streamed from Worker | Usage-based |
| GitHub | Source repo (`sean-m-higgins/seanmh.com`) | Free |

**Domain registrar:** Squarespace (nameservers pointed to Cloudflare)

**Previous hosting:** Vercel (decommissioned — custom domain removed, DNS records cleaned up)

## DNS

Nameservers are set in Squarespace to point to Cloudflare. All DNS records are managed in Cloudflare:

- `A @ 192.0.2.1` (proxied) — placeholder so the Worker can intercept traffic
- `A www 192.0.2.1` (proxied) — same, for www subdomain
- MX records managed by Cloudflare Email Routing

The actual A IPs are never reached — the Worker intercepts all requests at the edge. A proxied DNS record must exist for Cloudflare to route traffic through its network.

## Request Flow

```
1. Browser requests seanmh.com
2. Cloudflare DNS resolves (proxied)
3. Cloudflare Worker intercepts (route: seanmh.com/*)
4. If path starts with /api/, Worker handles it directly (/api/ask, /api/score)
5. If path is /systems/*, /travel/* or /films/*, proxy to Blueprint, Travel or Films before inspecting version state
6. Otherwise Worker checks for ?v= param or pv cookie
7. If neither: serve the default version (a-scroll), set cookie
8. Fetch from the selected origin and return X-Portfolio-Version
```

## Cost

The core site routing and Pages deployments run on free tiers. Total for static portfolio hosting: **$0/month**. The optional terminal `ask` command uses Anthropic API calls if `ANTHROPIC_API_KEY` is configured; otherwise the terminal falls back to local content-grounded answers.
