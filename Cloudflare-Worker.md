# Cloudflare Worker

The Worker sits at the edge and routes every request to `seanmh.com` to one of the three Cloudflare Pages origins.

**Source:** `worker.js` on the `main` branch

**Routes:** `seanmh.com/*`, `www.seanmh.com/*`

## Behavior

1. **Manual switch (`?v=b-card`):** If a `?v=` query param is present, proxy to that version and set a new cookie. The param is stripped before proxying.
2. **Return visit (has cookie):** Route to the version stored in the `pv` cookie.
3. **First visit (no cookie):** Randomly assign a version using weighted selection, set the cookie.

## Cookie

- **Name:** `pv`
- **Value:** version name (e.g. `a-scroll`, `b-card`, `c-terminal`)
- **TTL:** 30 minutes (`Max-Age=1800`)
- **Flags:** `Path=/; SameSite=Lax`

## Version Weights

Currently approximately equal:

```javascript
{ name: 'a-scroll',   weight: 34 }
{ name: 'b-card',     weight: 33 }
{ name: 'c-terminal', weight: 33 }
```

To favor a version, adjust the weights (e.g. `50/25/25`). Weights are relative, not percentages.

## Debug Header

Every response includes `X-Portfolio-Version: <name>` for debugging. Check it in browser DevTools → Network → Response Headers.

## Deployment

The Worker was created via the Cloudflare Dashboard using the "Hello World" starter (not connected to Git). It is **not auto-deployed** from the repo.

## Updating the Worker

1. Edit `worker.js` on `main`, commit, push
2. Copy the updated code into Cloudflare Dashboard → Workers → `seanmhdotcom` → Edit Code
3. Save and Deploy

The source in the repo is the canonical copy, but it must be manually pasted into the Cloudflare dashboard after changes.
