# Architecture

## Services

| Service | Role | Tier |
|---------|------|------|
| Cloudflare DNS | Nameservers for seanmh.com | Free |
| Cloudflare Pages (x3) | Static hosting for each version | Free (unlimited bandwidth, 500 builds/mo) |
| Cloudflare Workers | Edge routing / version assignment | Free (100k requests/day) |
| Cloudflare Email Routing | Email forwarding for @seanmh.com | Free |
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
4. Worker checks for ?v= param or pv cookie
5. If neither: randomly pick version, set cookie
6. Fetch from chosen origin (e.g. seanmh-scroll.pages.dev)
7. Return response with X-Portfolio-Version header
```

## Cost

Everything runs on free tiers. Total: **$0/month**.
