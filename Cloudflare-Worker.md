# Cloudflare Worker

The Worker sits at the edge and routes requests to `seanmh.com` to one of the three Cloudflare Pages origins. It also owns `/api/*` routes before any version proxying so API traffic never falls through to a Pages origin.

**Source:** `worker.js` on the `main` branch

**Routes:** `seanmh.com/*`, `www.seanmh.com/*`

## Request Flow

1. Browser requests `seanmh.com`.
2. Worker parses the public URL.
3. If the path starts with `/api/`, the Worker handles it directly.
4. Otherwise, Worker checks for a `?v=` param, then the `pv` cookie, then weighted random assignment.
5. Worker proxies the request to the chosen Pages origin.
6. Worker returns the proxied response with `X-Portfolio-Version` and appropriate cookie/cache headers.

## Version Routing Behavior

1. **Manual switch (`?v=b-card`):** If a valid `?v=` query param is present, proxy to that version and set a new cookie. The param is stripped before proxying.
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

## `/api/ask`

The terminal version's `ask <question>` command calls `POST /api/ask`. This route is handled by the Worker before the version proxy.

### Request

```json
{
  "question": "What has Sean built?",
  "context": "Grounding context built by the terminal client..."
}
```

The client builds `context` from the same baked-in content used by terminal commands: site info, experience, projects, education, and recent generated git log entries. The Worker caps the context length before forwarding it.

### Response

- Success: streams Anthropic Server-Sent Events directly back to the browser (`Content-Type: text/event-stream`).
- Missing secret/unconfigured infra: `503 {"error":"ask service not configured"}`.
- Rate limited: `429 {"error":"Rate limit reached — please try again later."}`.
- Unknown `/api/*` route: JSON `404`.

The terminal client treats API errors as recoverable and falls back to a local, content-grounded answer.

### Required Cloudflare bindings

| Binding | Type | Purpose |
|---|---|---|
| `ANTHROPIC_API_KEY` | Worker secret | Server-side Anthropic API key. Never exposed to the client. |
| `ASK_RL` | Workers KV namespace | Best-effort per-IP rate limiting. |

Current guardrails in `worker.js`:

- Model constant: `claude-haiku-4-5-20251001` (verify current model ID before deploying).
- Max output tokens: `512`.
- Max question length: `500` chars.
- Rate limit: `10` requests per IP per hour.
- System prompt scopes answers to Sean and instructs the model not to invent facts beyond the provided context.

> ⚠️ **Pending redesign (not yet in `worker.js`):** the intended posture is **secret-gated** rather than public, on **Claude Sonnet 5**. A reference implementation now exists on `version/c-terminal` as an Astro route (`src/pages/api/ask.ts`): it verifies a shared `ASK_SECRET` (constant-time) before calling the model, caps question/context/`max_tokens`, and passes the SSE stream straight through. **That route is shadowed at `seanmh.com`** because this front worker owns `/api/*` — so until the secret gate + Sonnet 5 are ported into `worker.js` here, the live endpoint remains public Haiku. When porting, add an `ASK_SECRET` Worker secret and switch `ASK_MODEL` to `claude-sonnet-5`; the client already sends `{ question, context, secret }` and handles `401` by re-prompting.

## Caching

Document responses are returned with `Cache-Control: private, no-store` so a per-visitor version assignment is never cached and served to a different visitor. API responses are also `no-store`.

## Redirects

The Worker proxies origins with `redirect: 'manual'`. If an origin returns a `Location` header pointing back at its own `*.pages.dev` origin, the Worker rewrites it to the public URL so redirects stay on `seanmh.com`. Cross-origin and unusual `Location` values are passed through untouched.

## Request Forwarding & Errors

- The original request's method, headers, and body are forwarded to the chosen Pages origin for non-API routes.
- If the chosen origin is unreachable, the Worker returns a **502** with a plain-text message, `Cache-Control: no-store`, and the `X-Portfolio-Version` header.
- API route errors are JSON and are not proxied to Pages.

## Version Weights

Currently approximately equal:

```javascript
{ name: 'a-scroll',   weight: 34 }
{ name: 'b-card',     weight: 33 }
{ name: 'c-terminal', weight: 33 }
```

To favor a version, adjust the weights (e.g. `50/25/25`). Weights are relative, not percentages.

## Debug Header

Every proxied version response includes `X-Portfolio-Version: <name>` for debugging. Check it in browser DevTools → Network → Response Headers.

## Deployment

The Worker was created via the Cloudflare Dashboard using the "Hello World" starter (not connected to Git). It is **not auto-deployed** from the repo.

## Updating the Worker

1. Edit `worker.js` on `main`, commit, push.
2. Copy the updated code into Cloudflare Dashboard → Workers → `seanmhdotcom` → Edit Code.
3. Ensure required bindings/secrets exist if `/api/ask` changed.
4. Save and Deploy.

The source in the repo is the canonical copy, but it must be manually pasted into the Cloudflare dashboard after changes.
