# Development

## Tech Stack

- **Framework:** Astro 5.x (static output)
- **Styling:** Tailwind CSS 4.x (via Vite plugin)
- **Integrations:** @astrojs/react, @astrojs/sitemap, @astrojs/cloudflare
- **Fonts:** Inter, JetBrains Mono (Google Fonts)

> **Note:** The `@astrojs/cloudflare` adapter is installed on each version branch. Cloudflare Pages uses it during builds. The main-branch Worker (the routing proxy) is separate and does not use this adapter.

## Local Setup

```bash
git clone https://github.com/sean-m-higgins/seanmh.com.git
cd seanmh.com
git checkout version/a-scroll  # or whichever version
npm install
npm run dev      # localhost:4321
```

## Commands

| Command | Description |
|---------|-------------|
| `npm run dev` | Start dev server on localhost:4321 |
| `npm run build` | Production build to `dist/` |
| `npm run preview` | Preview production build locally |

## Working on a Specific Version

Always check out the version branch you want to work on:

```bash
git checkout version/a-scroll    # scroll version
git checkout version/b-card      # card version
git checkout version/c-terminal  # terminal version
```

Each branch has its own layouts, components, pages, and styles. The `main` and `content` branches do not contain buildable Astro sites.

## Testing Version Switching Locally

`scripts/dev-proxy.mjs` is a local stand-in for the Cloudflare Worker. It serves all three version builds from **one origin** (so cross-document view transitions, which require same-origin navigation, work locally) and mirrors the Worker's routing: `?v=` override → `pv` cookie → weighted random assignment.

1. Build and preview each version worktree on its own port:

   ```bash
   # in each version's checkout/worktree
   a-scroll:   npm run preview -- --port 4321
   b-card:     npm run preview -- --port 4322
   c-terminal: npm run preview -- --port 4323
   ```

2. Start the proxy (Node 18+ required — it uses the built-in `fetch`; the repo pins Node 20 via `.nvmrc`):

   ```bash
   node scripts/dev-proxy.mjs        # serves http://localhost:8787
   PORT=9000 node scripts/dev-proxy.mjs   # override the port
   ```

3. Open `http://localhost:8787` in Chrome/Edge and use the switcher.

The proxy mirrors the production Worker's behavior — weighted selection, cookie refresh only on document navigations or a forced `?v=`, `Location` rewriting, body forwarding, and a 502 when an upstream preview isn't running. The one deliberate difference: the dev `pv` cookie omits the `Secure` flag because the proxy is served over plain HTTP.

To test against the real edge instead, deploy to Cloudflare Pages and use the `.pages.dev` URLs or `seanmh.com`.
