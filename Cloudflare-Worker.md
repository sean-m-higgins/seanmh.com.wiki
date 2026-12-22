# Cloudflare Worker

## Version H integration

`h-gaudi` maps to `https://seanmh-gaudi.pages.dev` using the existing portfolio `?v=` and `pv` cookie contract. `a-scroll` remains the default. Preserve H's `seed` parameter when stripping the routing parameter; its mosaic composition depends on it. Local proxy port: 4329. H is absent from the shared switcher and discovered through [[Nexus]]. Worker version `035922bc-9196-4180-ae65-3c9e0c9ec1db` was deployed and smoke-tested September 21, 2026. See [[Gaudi]].

The Worker sits at the edge and routes requests to `seanmh.com` to one of four portfolio Cloudflare Pages origins (plus the manual-only [[Nexus]], [[Halfpipe Game]] and [[Counter Game]] origins). Visitors who express no preference all get **`a-scroll`**; the others are reached by an explicit `?v=` or a sticky cookie. It owns `/api/*`, deterministic discovery files, and the three stable path namespaces — Version F's `/systems/*`, Version G's `/travel/*` and Version I's `/films/*` — before any preference-based routing.

**Source:** `worker.js` on the `main` branch

**Routes:** `seanmh.com/*`, `www.seanmh.com/*`

## Request Flow

1. Browser requests `seanmh.com`.
2. Worker parses the public URL.
3. If the path starts with `/api/`, the Worker handles it directly.
4. Discovery files are served directly, and `/systems/*`, `/travel/*` and `/films/*` are proxied to Blueprint, Travel and Films without consulting or changing `pv`.
5. Otherwise, Worker checks for a `?v=` param, then the `pv` cookie, then falls back to `DEFAULT_VERSION` (`a-scroll`).
6. Worker proxies the request to the chosen Pages origin and applies the appropriate cookie/cache headers.

## Version Routing Behavior

1. **Manual switch (`?v=b-card`):** If a valid `?v=` query param is present, proxy to that version and set a new cookie. The param is stripped before proxying.
2. **Return visit (has cookie):** Route to the version stored in the `pv` cookie.
3. **First visit (no cookie):** Serve `DEFAULT_VERSION` (`a-scroll`), set the cookie.

### Routable vs. default

Two lists back this in `worker.js`:

- `VERSIONS` — the four portfolio origins (`a-scroll`, `b-card`, `c-terminal`, `h-gaudi`). `DEFAULT_VERSION` is `VERSIONS[0]`, so **keep `a-scroll` first**; it is the only version ever served to someone who did not ask for it.
- `ROUTABLE = [...VERSIONS, NEXUS, GAME, GAME_2D]` — everything the Worker will proxy when named explicitly. `findVersion()` (used for both `?v=` and the `pv` cookie) resolves against this, so `?v=nexus` routes to `seanmh-nexus.pages.dev`, `?v=d-3d-game` to `seanmh-3d-game.pages.dev`, and `?v=e-2d-game` to `seanmh-2d-game.pages.dev`, each with a sticky cookie.

The [[Nexus]] and the [[Halfpipe Game]] are therefore reachable **only** by explicit `?v=` — never served by default. Their behavior (cookie stickiness, exclusion from the default) is covered by `test/worker.test.js`, alongside a test asserting that a visitor with no preference always lands on `a-scroll`.

## `/systems/*` (Version F)

[[Blueprint]] is durable content rather than a homepage preference. `/systems` permanently redirects to `/systems/`; the complete `/systems/*` namespace is then proxied to `seanmh-blueprint.pages.dev` with the prefix removed. Blueprint's own asset URLs include the public prefix, so `/systems/_astro/*` returns to the same origin regardless of the visitor's cookie.

The direct Pages origin declares `X-Robots-Tag: noindex`; the Worker removes that origin-only header at the public, self-canonical path. It also removes upstream cookies, returns `X-Portfolio-Version: f-blueprint`, and allows the document to revalidate publicly. Tests cover path precedence, asset ownership, canonical redirect, origin redirect rewriting, cookie isolation, and header stripping.

## `/travel/*` (Version G)

[[Travel]] is the second path app and resolves the same way: `/travel` permanently redirects to `/travel/`, the namespace is proxied to `seanmh-travel.pages.dev` with the prefix stripped, the origin's `noindex` and any upstream cookie are removed, and `X-Portfolio-Version: g-travel` is returned. All path apps are matched from one `PATH_APPS` table before `?v=` or `pv` is consulted.

It differs from Blueprint in one way: **`/?v=g-travel` is kept as a non-sticky 302 redirect to `/travel/`**, so the familiar `?v=` entry point still works without storing a preference. Nothing else about the request sets `pv`.

The Worker also rewrites relative `Location` headers back under the public prefix, which the archived Norway plan depends on — Cloudflare Pages answers `…/norway-2026-pretrip.html` with a 308 that strips the `.html`, and the rewritten header keeps that redirect inside `/travel/`.

## `/films/*` (Version I)

[[Films]] is the third path app and resolves exactly like Blueprint: `/films` permanently redirects to `/films/`, the namespace is proxied to `seanmh-films.pages.dev` with the prefix stripped, the origin's `noindex` and any upstream cookie are removed, and `X-Portfolio-Version: i-films` is returned. There is no `?v=i-films` alias. The sitemap index lists `/films/sitemap-0.xml`.

MP4s are the one exception to plain proxying. Cloudflare Pages ignores `Range`, so `GET /films/*.mp4` is answered from the Workers Cache API instead: the Worker reads the origin's `ETag` with a `HEAD`, stores the whole file once per data centre under `<path>?etag=<etag>`, and lets `cache.match()` return a `206` for the requested range (or a `304` for a matching `If-None-Match`). The edge copy is immutable per ETag; the response to the browser stays `public, max-age=0, must-revalidate`. Without an ETag, or on any failure, the request falls back to the plain proxy. See the Media section of [[Films]].

Deployed November 17, 2026 from `main` commit `59f6099` and smoke-tested: `/films/` and `/films/grain/` return 200 with `X-Portfolio-Version: i-films` and no `pv`, `/films` returns 308, and `/`, `/?v=h-gaudi`, `/travel/` and `/systems/` were unchanged.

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

The endpoint is **not public**: callers must present the shared access secret (`ASK_SECRET` Worker secret) that the terminal client collects at its masked prompt. No valid secret ⇒ no paid model call. Rotate `ASK_SECRET` to revoke access.

### Request

```json
{
  "question": "What has Sean built?",
  "context": "Grounding context built by the terminal client...",
  "secret": "the shared access secret Sean hands out"
}
```

The client builds `context` from the same baked-in content used by terminal commands: site info, experience, projects, education, and recent generated git log entries. The Worker caps the context length before forwarding it.

### Server-side context (invisible to the browser)

The Worker also appends an **optional server-side grounding context** — e.g. a much more detailed résumé — stored as a KV value under key `server-context` in the `ASK_RL` namespace. Properties:

- Never ships to the browser and never lives in the (public) repo — it exists only in Cloudflare KV.
- Appended **after the secret gate**, so only secret-holders can even query it. Anything in it can still surface in answers, so keep it "share with a recruiter" private, not actually-sensitive.
- Capped at 24,000 chars (~7.5K tokens). Missing key/binding or a KV error degrades to client-context-only behavior.
- Update it in Dashboard → Storage & Databases → KV → (ASK_RL namespace) → key `server-context`. Changes apply on the next request, no redeploy needed.

### Response

- Success: streams Anthropic Server-Sent Events directly back to the browser (`Content-Type: text/event-stream`).
- Missing/wrong secret: `401 {"error":"invalid secret"}` — the terminal client clears its stored secret and re-prompts.
- Unconfigured infra (no `ANTHROPIC_API_KEY` or `ASK_SECRET`): `503 {"error":"ask service not configured"}`.
- Rate limited: `429 {"error":"Rate limit reached — please try again later."}`.
- Unknown `/api/*` route: JSON `404`.

The terminal client treats non-401 API errors as recoverable and falls back to a local, content-grounded answer.

### Required Cloudflare bindings

| Binding | Type | Purpose |
|---|---|---|
| `ANTHROPIC_API_KEY` | Worker secret | Server-side Anthropic API key. Never exposed to the client. |
| `ASK_SECRET` | Worker secret | Shared access secret gating the endpoint. Hand out to grant access; rotate to revoke. |
| `ASK_RL` | Workers KV namespace | Best-effort per-IP rate limiting (also throttles brute-force guesses at the secret — it runs before the secret check), storage for the optional `server-context` value, and both leaderboards: `/api/score` (`hp:top`) and `/api/score/boxing` (`bx:top`). One namespace, separate keys. |

Current guardrails in `worker.js`:

- Model constant: `claude-sonnet-5`, with `thinking: {type: "disabled"}` (Sonnet 5 defaults to adaptive thinking when the field is omitted; disabling keeps responses fast).
- Secret compared in constant time (`timingSafeEqual`), checked after the rate limit so guesses burn quota.
- Max output tokens: `600`.
- Max question length: `500` chars.
- Rate limit: `10` requests per IP per hour.
- System prompt scopes answers to Sean and instructs the model not to invent facts beyond the provided context.

> A near-identical reference implementation lives on `version/c-terminal` as an Astro route (`src/pages/api/ask.ts`). It is **shadowed at `seanmh.com`** because this front worker owns `/api/*`; it only answers when the c-terminal Pages origin is hit directly, and is what `astro dev` serves locally (via `.dev.vars`). Keep the two in sync when changing the contract.

## `/api/score`

The [[Halfpipe Game]]'s global top-10 leaderboard. Public (no secret — it stores three initials and a number, nothing else), backed by the same `ASK_RL` KV namespace under key `hp:top`: one small JSON list of `{ i: initials, s: score, t: epoch-ms }`.

### Requests

- `GET /api/score` → `{ "top": [{ "i": "SMH", "s": 12345, "t": ... }] }` — degrades to `{ "top": [] }` when KV isn't bound, so the client simply hides the board.
- `POST /api/score` with `{ "initials": "SMH", "score": 12345, "run": { "dur": 78, "landings": 12 } }` → `{ "top": [...], "rank": 4 }` (`rank: null` when the score doesn't make the cut; the list holds ten).

### Guardrails

Anti-forgery is proportionate, not perfect — the goal is making cheating more effort than playing:

- **Validation:** initials must match `[A-Z0-9]{1,3}` (lowercase is upcased); score must be a positive integer ≤ 5,000,000. Violations → `400`.
- **Plausibility ceiling** (→ `422`): derived from the game's own scoring math. One trick tops out around 9k points, tricks land at most every ~3s, and the chain grows by 1 per landing — so a run with `n` landings can't beat `9000 × n(n+1)/2`, and `n` itself is bounded by the claimed duration (`5s ≤ dur ≤ 600s`, `landings ≤ dur/3`).
- **Rate limit:** 30 submissions per IP per hour, via the same KV counter pattern as `/api/ask` (`isRateLimited` is shared, per-route key prefixes `ask:`/`score:`). → `429`.
- **No KV binding:** `POST` → `503`, `GET` → empty list; the game hides the panel rather than breaking.

All `/api/score` behavior (degradation, validation, ranking/capping, rate limiting) is covered by `test/worker.test.js`.

## `/api/score/boxing`

The [[Counter Game]]'s global top-10, kept deliberately **separate** from `/api/score` rather than sharing it: its own `bx:top` KV key, its own `score:boxing:` rate-limit prefix, and its own plausibility ceiling derived from the boxing scoring formula. Neither game can write onto the other's board or exhaust the other's limit.

`readTopList(env, key)` is shared between the two, which is the only coupling.

### Requests

- `GET /api/score/boxing` → `{ "top": [...] }`, same shape and same empty-list degradation as `/api/score`.
- `POST /api/score/boxing` with `{ "initials": "SMH", "score": 12345, "run": { "dur": 84, "counters": 107, "maxChain": 61, "hits": 3 } }` → `{ "top": [...], "rank": 4 }`.

### Guardrails

- **Validation:** same initials and score rules as `/api/score`.
- **Plausibility ceiling** (→ `422`): a single counter tops out at `100 × 1.5 perfect × 4× chain = 600`, so a run cannot beat `600 × counters`. Since combinations shipped (December 22, 2026) the game sends counters and follow-ups added together as `counters`. The run stats must also be internally consistent — `5s ≤ dur ≤ 300s`, at most 4 counters/sec, `maxChain ≤ counters`, and `hits ≤ dur × 2`.
- **Rate limit / no KV:** identical behavior to `/api/score`.

> The `dur ≤ 300s` ceiling is load-bearing on the game side: the client's drain ramp is tuned so every bout, even a flawless one, ends well inside it. If that tuning changes, this bound has to be rechecked or good runs will silently `422`. See [[Counter Game]] → Difficulty.

Covered by `test/worker.test.js` (board isolation, run-stat validation, ranking, independent rate limiting, KV degradation).

## Caching

Document responses are returned with `Cache-Control: private, no-store` so a per-visitor version assignment is never cached and served to a different visitor. API responses are also `no-store`.

## Redirects

The Worker proxies origins with `redirect: 'manual'`. If an origin returns a `Location` header pointing back at its own `*.pages.dev` origin, the Worker rewrites it to the public URL so redirects stay on `seanmh.com`. Cross-origin and unusual `Location` values are passed through untouched.

## Request Forwarding & Errors

- The original request's method, headers, and body are forwarded to the chosen Pages origin for non-API routes.
- If the chosen origin is unreachable, the Worker returns a **502** with a plain-text message, `Cache-Control: no-store`, and the `X-Portfolio-Version` header.
- API route errors are JSON and are not proxied to Pages.

## Why there is no rotation

The Worker originally assigned a first-time visitor a version at random, weighted `34/33/33`. That was removed: `pickVersion()` and the `weight` fields are gone, and `DEFAULT_VERSION` is served instead.

Serving three different pages from the same URL made the canonical content non-deterministic, which works against indexing and turns Core Web Vitals field data into an unattributable mix of three separate codebases.

The replacement is deliberately a stable default for **everyone**, not a crawler carve-out. Detecting search-engine user agents and serving them a fixed version while humans kept rotating would be [cloaking](https://developers.google.com/search/docs/essentials/spam-policies#cloaking) — a policy violation, and a much worse outcome than the problem it solves.

To change which version is canonical, reorder `VERSIONS` so the intended one is first (`DEFAULT_VERSION = VERSIONS[0]`), and update the default-version test in `test/worker.test.js`.

## Debug Header

Every proxied version response includes `X-Portfolio-Version: <name>` for debugging. Check it in browser DevTools → Network → Response Headers.

## Deployment

The Worker deploys from the repo with wrangler — `wrangler.jsonc` on `main` names the worker (`seanmhdotcom`), points at `worker.js`, and declares the `ASK_RL` KV namespace binding, so **code and bindings ship together atomically**. It is still not auto-deployed on push; deploying is a manual (but one-command) step.

## Updating the Worker

1. Edit `worker.js` on `main`, commit, push.
2. From the `main` checkout: `npx wrangler deploy` (requires a one-time `npx wrangler login`).

Notes:
- Secrets (`ANTHROPIC_API_KEY`, `ASK_SECRET`) are never touched by deploys — manage them via `wrangler secret put <NAME>` or the dashboard.
- `keep_vars: true` in the config preserves any plaintext vars set in the dashboard.
- Routes (`seanmh.com/*`, `www.seanmh.com/*`) are managed in the dashboard and left untouched by deploys.
- **History lesson:** the old flow was pasting code into the dashboard editor and adding bindings by hand in Settings. That's how the `ASK_RL` binding ended up missing for weeks — KV-dependent features (rate limiting, server-side ask context) silently no-oped because the code degrades gracefully when `env.ASK_RL` is absent. Declaring bindings in `wrangler.jsonc` makes that failure mode impossible.
- ⚠️ Never run `wrangler deploy` / `npm run deploy` from a **version branch** worktree against the router's name — `version/c-terminal`'s own `wrangler.jsonc` is deliberately named `seanmh-terminal` (not `seanmhdotcom`) so a stray deploy can't replace the router.
