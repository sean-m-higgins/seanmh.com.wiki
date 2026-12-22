# Development

## Tech Stack

Every version branch is a static Astro site; the stack below is checked against each branch's `package.json`.

- **Framework:** Astro 7.x (static output; no SSR adapter — Cloudflare Pages serves `dist/` as plain files)
- **Integrations:** `@astrojs/sitemap` on every branch
- **Styling:** Tailwind CSS 4.x (via the Vite plugin) everywhere except `version/f-blueprint` and `version/g-travel`, which use plain CSS custom properties
- **3D:** three.js on `b-card`, `d-3d-game`, `nexus`, `g-travel` and `h-gaudi`
- **Node:** 22.12 or newer. Each branch's `.nvmrc` pins it for Cloudflare Pages (22.12.0; 22.23.2 on `d-3d-game`, `e-2d-game`, `h-gaudi` and `i-films`), and `~/SoftLot/MyWebsite/.tool-versions` pins 22.23.2 for every local worktree.

Each version keeps its own type:

| Version | Fonts |
|---|---|
| `a-scroll` | Inter, JetBrains Mono, Caveat (Google Fonts) |
| `b-card`, `c-terminal`, `nexus` | Inter, JetBrains Mono (Google Fonts) |
| `d-3d-game` | Archivo (self-hosted via Astro fonts) |
| `e-2d-game` | League Gothic, JetBrains Mono (self-hosted) |
| `f-blueprint` | System stacks only: Inter if installed, system UI and monospace |
| `g-travel` | System stacks: Iowan Old Style / Baskerville display, system sans and monospace |
| `h-gaudi` | Cormorant Garamond and Manrope (self-hosted via Fontsource) |
| `i-films` | Iowan Old Style / Palatino serif for the films, with Inter and JetBrains Mono from Google Fonts |

The main-branch Worker (the routing proxy) is a separate plain Worker bundle, deployed with `wrangler` from `main`; see [[Cloudflare Worker]].

## Local Setup

Every branch is checked out once, as a git worktree under `~/SoftLot/MyWebsite/wt/` (`main` stays in `seanmh.com/`), so versions never share a working tree. The branch-to-worktree map and the preview ports live in `AGENTS.md` on `main`.

```bash
git clone https://github.com/sean-m-higgins/seanmh.com.git
cd seanmh.com
git worktree add ../wt/a-scroll version/a-scroll   # or whichever version
cd ../wt/a-scroll
npm install
npm run dev      # localhost:4321
```

Branch-specific setup lives in each branch's `README.md` and `AGENTS.md`. For Version H (Casa Higgins), see [[Gaudi]] for browser checks and artifact generation.

## Commands

| Command | Description |
|---------|-------------|
| `npm run dev` | Start the dev server on localhost:4321. On `version/c-terminal`, `predev` first generates `src/content/git-log.ts`. |
| `npm run check` | `astro check` (plus `tsc --noEmit` on `version/c-terminal`). |
| `npm test` | Unit tests, on `e-2d-game`, `g-travel`, `h-gaudi` and `i-films` only. |
| `npm run build` | Production build to `dist/`. On `version/c-terminal`, `prebuild` first generates `src/content/git-log.ts`. |
| `npm run preview` | Preview the production build locally (pass `-- --port N` to use the version's port). |

## Working on a Specific Version

Work in that version's worktree (`~/SoftLot/MyWebsite/wt/<name>`), not by switching branches in one checkout. Each branch has its own layouts, components, pages, and styles. `main` holds the router Worker, not an Astro site; `content` holds the canonical shared files and is never deployed (see [[Branching Strategy]]).


## Terminal Version Notes

`version/c-terminal` has a real interactive command engine after its boot animation. See [[Terminal Command Engine]] for the command registry and implementation details.

Generated git history:

- `scripts/write-git-log.mjs` runs on `predev` and `prebuild`.
- It writes `src/content/git-log.ts` from `git log --oneline -n 20`.
- `src/content/git-log.ts` is gitignored; do not commit it.
- If you want to refresh it manually: `node scripts/write-git-log.mjs`.

The `ask <question>` command can be tested locally without Cloudflare secrets: `/api/ask` will be unavailable in a plain Astro dev server, so the terminal falls back to its local content-grounded answer. To test the live Worker-backed Claude stream, deploy the Worker with `ANTHROPIC_API_KEY` and `ASK_RL` configured; see [[Cloudflare Worker]].

## Testing Version Switching Locally

`scripts/dev-proxy.mjs` is a local stand-in for the Cloudflare Worker. It serves every version build from **one origin** (so cross-document view transitions, which require same-origin navigation, work locally) and mirrors the Worker's routing: `?v=` override → `pv` cookie → `DEFAULT_VERSION` (`a-scroll`).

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

   A cookieless visit lands on `a-scroll` as in production; `b-card`, `c-terminal`, `h-gaudi`, both games, and Nexus are reached by `?v=` or cookie. Blueprint, Travel and Films are always reached at `/systems/`, `/travel/` and `/films/` and ignore the version cookie.

2. Start the proxy (it uses the built-in `fetch`; run it with the same Node 22 as everything else):

   ```bash
   node scripts/dev-proxy.mjs        # serves http://localhost:8787
   PORT=9000 node scripts/dev-proxy.mjs   # override the port
   ```

3. Open `http://localhost:8787` in Chrome/Edge and use the switcher.

The proxy mirrors the production Worker's behavior — the same `a-scroll` default, cookie refresh only on document navigations or a forced `?v=`, `Location` rewriting, body forwarding, and a 502 when an upstream preview isn't running. The one deliberate difference: the dev `pv` cookie omits the `Secure` flag because the proxy is served over plain HTTP.

To test against the real edge instead, deploy to Cloudflare Pages and use the `.pages.dev` URLs or `seanmh.com`.
