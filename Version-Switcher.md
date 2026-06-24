# Version Switcher

Each version branch includes a `VersionSwitcher.astro` component that lets visitors manually switch between portfolio versions.

## UI

A floating pill in the bottom-left corner showing three links: **Scroll**, **Card**, **Terminal**. The current version is highlighted with the accent color. The component uses a glass-blur backdrop and supports dark mode.

## Location Per Branch

| Branch | Layout File | Component |
|--------|------------|-----------|
| `version/a-scroll` | `src/layouts/BaseLayout.astro` | `src/components/VersionSwitcher.astro` |
| `version/b-card` | `src/layouts/CardLayout.astro` | `src/components/VersionSwitcher.astro` |
| `version/c-terminal` | `src/layouts/TerminalLayout.astro` | `src/components/VersionSwitcher.astro` |

## How It Works

1. Clicking a non-current version navigates to `/?v=<name>` (e.g. `/?v=b-card`)
2. The link has `data-astro-reload` to force a full page reload (bypasses Astro ViewTransitions client-side routing, which would otherwise prevent the switch from working since each version is a completely different site)
3. The Cloudflare Worker intercepts this request
4. Worker proxies to the requested version's origin
5. Worker sets a new `pv` cookie so subsequent requests stay on that version

To exercise this flow locally (all versions on one origin), use the dev proxy — see [Development → Testing Version Switching Locally](Development#testing-version-switching-locally).

## Meta Tag

Each version's layout includes a meta tag identifying the version:

```html
<meta name="portfolio-version" content="a-scroll" />
```

This is set per branch (the `current` variable in the component and the meta tag content differ on each branch).

## Modifying the Switcher

The component is independent on each branch. If you change the design, you need to update it on all three version branches. If adding a new version, add it to the `versions` array in the component on every branch.
