# Cloudflare Pages

Eight Cloudflare Pages projects are connected to the same GitHub repo, each watching a different branch.

## Projects

| Project | Branch | Build Command | Output Dir | URL |
|---------|--------|---------------|------------|-----|
| seanmh-scroll | `version/a-scroll` | `npm run build` | `dist` | seanmh-scroll.pages.dev |
| seanmh-card | `version/b-card` | `npm run build` | `dist` | seanmh-card.pages.dev |
| seanmh-terminal | `version/c-terminal` | `npm run build` | `dist` | seanmh-terminal.pages.dev |
| seanmh-nexus | `version/nexus` | `npm run build` | `dist` | seanmh-nexus.pages.dev |
| seanmh-3d-game | `version/d-3d-game` | `npm run build` | `dist` | seanmh-3d-game.pages.dev (see [[Halfpipe Game]]; created via the Cloudflare API rather than the dashboard — same git-connected config as the others) |
| seanmh-2d-game | `version/e-2d-game` | `npm run build` | `dist` | seanmh-2d-game.pages.dev (see [[Counter Game]]) |
| seanmh-blueprint | `version/f-blueprint` | `npm run build` | `dist` | seanmh-blueprint.pages.dev (see [[Blueprint]]; public through `/systems/`) |
| seanmh-travel | `version/g-travel` | `npm run build` | `dist` | seanmh-travel.pages.dev (see [[Travel]]; public through `/travel/`) |

## Adding a Pages Project (reference)

**Pending addition:** `seanmh-gaudi` watches `version/h-gaudi`, builds with `npm run build`, and serves `dist`. Use H's `.nvmrc`. Verify the origin before releasing Worker routing or discovery links. Once provisioned this becomes the ninth project; it is not yet counted as deployed. See [[Gaudi]].

Several projects were added after the original three. Two things to know when another version follows:

- **The project name must match the origin in `worker.js` exactly** — the Worker hardcodes e.g. `seanmh-2d-game.pages.dev`. A mismatch surfaces as a **530** (origin DNS error) on `?v=`, which means routing is fine and only the origin is missing.
- `wrangler pages project create` only produces *direct-upload* projects. A git-connected project has to come from the dashboard or the Cloudflare API (which is how `seanmh-3d-game` was made).

Each version branch carries `.nvmrc`, so Pages selects the right Node automatically.

Verify a new version once its first build finishes:

```bash
curl -sI "https://seanmh.com/?v=e-2d-game" | grep -iE "http/|x-portfolio-version"
# want: 200 and x-portfolio-version: e-2d-game
```

## Auto-Deploy

Each project auto-deploys when its watched branch is pushed. No manual intervention needed.


## Terminal Build Artifact

The `seanmh-terminal` project runs the normal `npm run build`, which triggers `prebuild` on `version/c-terminal`. That prebuild step runs `scripts/write-git-log.mjs` and generates `src/content/git-log.ts` for the terminal `git log` command. The generated file is gitignored and should not be committed.

## Direct Access

The `.pages.dev` URLs are always accessible directly, bypassing the Worker. Useful for testing a specific version in isolation.

## Build Limits

Free tier: 500 builds/month per project. Each `git push` to a watched branch triggers a build.

## Setup (for reference)

To create a new Pages project:

1. Cloudflare Dashboard → Pages → Create Project → Connect to Git
2. Select repo: `sean-m-higgins/seanmh.com`
3. Set production branch to the version branch
4. Build command: `npm run build`
5. Output directory: `dist`
