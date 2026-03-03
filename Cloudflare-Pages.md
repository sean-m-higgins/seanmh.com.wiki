# Cloudflare Pages

Three Cloudflare Pages projects are connected to the same GitHub repo, each watching a different branch.

## Projects

| Project | Branch | Build Command | Output Dir | URL |
|---------|--------|---------------|------------|-----|
| seanmh-scroll | `version/a-scroll` | `npm run build` | `dist` | seanmh-scroll.pages.dev |
| seanmh-card | `version/b-card` | `npm run build` | `dist` | seanmh-card.pages.dev |
| seanmh-terminal | `version/c-terminal` | `npm run build` | `dist` | seanmh-terminal.pages.dev |

## Auto-Deploy

Each project auto-deploys when its watched branch is pushed. No manual intervention needed.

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
