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

The version switcher links (`/?v=b-card`) only work through the Cloudflare Worker in production. Locally, you can only run one version at a time. To test the switcher behavior, deploy to Cloudflare Pages and test via the `.pages.dev` URLs or `seanmh.com`.
