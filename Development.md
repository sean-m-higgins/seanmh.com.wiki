# Development

## Tech Stack

- **Framework:** Astro 5.x (static output)
- **Styling:** Tailwind CSS 4.x (via Vite plugin)
- **Integrations:** @astrojs/react, @astrojs/sitemap, @astrojs/cloudflare
- **Fonts:** Inter, JetBrains Mono (Google Fonts)

> **Note:** The `@astrojs/cloudflare` adapter is installed on each version branch. Cloudflare Pages uses it during builds. The main-branch Worker (the routing proxy) is separate and does not use this adapter.

## Local Setup

**Version H:** Casa Higgins previews on port **4329** and pins Node **22.23.2**. Its current stack is Astro 7, TypeScript, original SVG geometry, and an optional Three.js lightwell. See [[Gaudi]] for browser checks, artifact generation, and the branch-specific commands; the older stack summary above does not describe H.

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
| `npm run dev` | Start dev server on localhost:4321. On `version/c-terminal`, `predev` first generates `src/content/git-log.ts`. |
| `npm run build` | Production build to `dist/`. On `version/c-terminal`, `prebuild` first generates `src/content/git-log.ts`. |
| `npm run preview` | Preview production build locally |

## Working on a Specific Version

Always check out the version branch you want to work on:

```bash
git checkout version/a-scroll    # scroll version
git checkout version/b-card      # card version
git checkout version/c-terminal  # terminal version
```

Each branch has its own layouts, components, pages, and styles. The `main` and `content` branches do not contain buildable Astro sites.


## Terminal Version Notes

`version/c-terminal` has a real interactive command engine after its boot animation. See [[Terminal Command Engine]] for the command registry and implementation details.

Generated git history:

- `scripts/write-git-log.mjs` runs on `predev` and `prebuild`.
- It writes `src/content/git-log.ts` from `git log --oneline -n 20`.
- `src/content/git-log.ts` is gitignored; do not commit it.
- If you want to refresh it manually: `node scripts/write-git-log.mjs`.

The `ask <question>` command can be tested locally without Cloudflare secrets: `/api/ask` will be unavailable in a plain Astro dev server, so the terminal falls back to its local content-grounded answer. To test the live Worker-backed Claude stream, deploy the Worker with `ANTHROPIC_API_KEY` and `ASK_RL` configured; see [[Cloudflare Worker]].

## Testing Version Switching Locally

`scripts/dev-proxy.mjs` is a local stand-in for the Cloudflare Worker. It serves all three version builds from **one origin** (so cross-document view transitions, which require same-origin navigation, work locally) and mirrors the Worker's routing: `?v=` override → `pv` cookie → `DEFAULT_VERSION` (`a-scroll`).

1. Build and preview each version worktree on its own port:

   ```bash
   # in each version's checkout/worktree
   a-scroll:   npm run preview -- --port 4321
   b-card:     npm run preview -- --port 4322
   c-terminal: npm run preview -- --port 4323
   d-3d-game:  npm run preview -- --port 4324
   nexus:      npm run preview -- --port 4325
   e-2d-game:  npm run preview -- --port 4326
   f-blueprint: npm run preview -- --port 4327
   g-travel:   npm run preview -- --port 4328
   h-gaudi:    npm run preview -- --port 4329
   i-films:    npm run preview -- --port 4330
   ```

   A cookieless visit lands on `a-scroll` as in production; `b-card`, `c-terminal`, both games, and Nexus are reached by `?v=` or cookie. Blueprint, Travel and Films are always reached at `/systems/`, `/travel/` and `/films/` and ignore the version cookie.

2. Start the proxy (Node 18+ required — it uses the built-in `fetch`; the repo pins Node 20 via `.nvmrc`):

   ```bash
   node scripts/dev-proxy.mjs        # serves http://localhost:8787
   PORT=9000 node scripts/dev-proxy.mjs   # override the port
   ```

3. Open `http://localhost:8787` in Chrome/Edge and use the switcher.

The proxy mirrors the production Worker's behavior — the same `a-scroll` default, cookie refresh only on document navigations or a forced `?v=`, `Location` rewriting, body forwarding, and a 502 when an upstream preview isn't running. The one deliberate difference: the dev `pv` cookie omits the `Secure` flag because the proxy is served over plain HTTP.

To test against the real edge instead, deploy to Cloudflare Pages and use the `.pages.dev` URLs or `seanmh.com`.
