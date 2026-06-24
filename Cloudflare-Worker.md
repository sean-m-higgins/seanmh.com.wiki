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
- **Flags:** `Path=/; SameSite=Lax; Secure; HttpOnly`

`HttpOnly` keeps the cookie off `document.cookie` — the switcher never reads it from JS, it just navigates to `/?v=<name>`.

### When the cookie is refreshed

The cookie is only set on **page navigations** (document requests — `Sec-Fetch-Dest: document` or an HTML `Accept`) or on a **forced `?v=` switch**. Asset and subresource responses never set it. This prevents a stale in-flight subrequest from the previously-assigned version from overwriting a cookie that was just switched.

## Caching

Document responses are returned with `Cache-Control: private, no-store` so a per-visitor version assignment is never cached and served to a different visitor.

## Redirects

The Worker proxies origins with `redirect: 'manual'`. If an origin returns a `Location` header pointing back at its own `*.pages.dev` origin, the Worker rewrites it to the public URL so redirects stay on `seanmh.com`. Cross-origin and unusual `Location` values are passed through untouched.

## Request Forwarding & Errors

- The original request's method, headers, and body are forwarded to the origin (so non-GET requests work).
- If the chosen origin is unreachable, the Worker returns a **502** with a plain-text message, `Cache-Control: no-store`, and the `X-Portfolio-Version` header.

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
