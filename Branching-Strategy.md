# Branching Strategy

## Branches

| Branch | Purpose | Deploys To |
|--------|---------|------------|
| `main` | Docs + worker.js (not deployed as a site) | — |
| `content` | Staging for content-only changes | — |
| `version/a-scroll` | Scrollable single-page portfolio | seanmh-scroll.pages.dev |
| `version/b-card` | Single-viewport digital business card | seanmh-card.pages.dev |
| `version/c-terminal` | Terminal/CLI-themed portfolio | seanmh-terminal.pages.dev |
| `version/nexus` | 3D portal entry world (see [[Nexus]]) | seanmh-nexus.pages.dev — reachable only via `/?v=nexus` (the switcher's NEXUS launcher); intentionally not in the `VERSIONS` rotation |
| `version/d-3d-game` | Arcade snowboard halfpipe game (see [[Halfpipe Game]]) | seanmh-3d-game.pages.dev — reachable only via `/?v=d-3d-game`; intentionally not in the `VERSIONS` rotation |
| `version/e-2d-game` | 2D boxing score-attack game (see [[Counter Game]]) | seanmh-2d-game.pages.dev — reachable only via `/?v=e-2d-game`; intentionally not in the `VERSIONS` rotation |

## Content Contract

All versions share identical content files at these paths:

```
src/content/site.ts          # name, title, tagline, email, social links
src/content/experience.ts    # ExperienceEntry interface + experience array
src/content/projects.ts      # ProjectEntry interface + terminal/project metadata
src/assets/images/           # shared images (headshot, etc.)
```

These files are the **content contract** — meant to stay identical across all version branches, plus the shared switcher kit (`src/components/VersionSwitcher.astro`, `src/styles/transitions.css`). `scripts/check-shared.mjs` on `main` enforces this across `version/a-scroll`, `version/b-card`, `version/c-terminal`, and `version/d-3d-game` (it needs a worktree per branch). `version/nexus` is excluded — see its exception below. `projects.ts` was added for the interactive terminal command engine, but should remain shared so future visual versions can reuse the same project metadata.

> **Exception — `version/a-scroll` has diverged.** The scroll version now expands `experience.ts` (`description: string` → `highlights: string[]` for multi-bullet roles) and adds an a-scroll-only `src/content/about.ts` (`currentFocus`, `differentiators`, `testimonials`). `b-card` / `c-terminal` keep the original single-`description` shape. Re-syncing this content to other versions is a **manual port, not a cherry-pick**. See [[Scroll Experience]].

> **Gap — `version/e-2d-game` is out of contract.** It was branched before `2b7fd0b` ("Add the game to the universe dial"), so its `VersionSwitcher.astro` and `transitions.css` are one commit behind `content` and every other version branch. Like [[Nexus]] and `d-3d-game` it never imports the dial, so nothing is visibly broken — but it is not in `check-shared.mjs`'s enforced list either. To close it: cherry-pick `2b7fd0b` into the branch and add `version/e-2d-game` to the list in `scripts/check-shared.mjs`. See [[Counter Game]].

> **Exception — `version/nexus` doesn't use the switcher kit.** It keeps `src/components/VersionSwitcher.astro` and `src/styles/transitions.css` in the tree (inherited from `content`) but never imports them — the page has no header/footer chrome and no dial; the 3D portals themselves are the switcher. See [[Nexus]].

## Files That Differ Per Version

```
src/pages/          # each version composes its own pages
src/layouts/        # BaseLayout.astro / CardLayout.astro / TerminalLayout.astro
src/components/     # completely different per version
src/styles/         # different theme/typography per version
```

### Shared Switcher Kit

The Phase 1 universe dial is also intentionally synchronized across all version branches:

```
src/components/VersionSwitcher.astro
src/styles/transitions.css
```

Treat these like shared infrastructure: update on `content` first when practical, then cherry-pick to each version branch so the dial, view-transition names, and transition CSS stay byte-identical.

### Terminal-Only Generated Content

`version/c-terminal` generates `src/content/git-log.ts` at dev/build time via `scripts/write-git-log.mjs`. That file is gitignored and should not be committed. It is not part of the shared content contract.

## Updating Content Across All Versions

Use cherry-pick (not merge) because version branches diverge heavily in components/layouts. Content-only commits cherry-pick cleanly since the content files are identical in path and structure.

```bash
# 1. Make changes on the content branch
git checkout content
# edit src/content/site.ts, src/content/experience.ts, or src/content/projects.ts
git add -A && git commit -m "Update job title"

# 2. Cherry-pick to each version branch
git checkout version/a-scroll   && git cherry-pick <hash>
git checkout version/b-card     && git cherry-pick <hash>
git checkout version/c-terminal && git cherry-pick <hash>

# 3. Push all
git push origin version/a-scroll version/b-card version/c-terminal
```

## Adding a New Version

```bash
git checkout -b version/d-whatever version/a-scroll
# Rewrite src/pages/, src/layouts/, src/components/, src/styles/
# Keep shared src/content/ files and src/assets/ untouched unless the change is intentionally shared
# Push branch
```

Then in Cloudflare:
1. Create a new Pages project pointing to the new branch
2. Add the new version to the `VERSIONS` array in `worker.js`
3. Add it to the `VersionSwitcher.astro` component on all branches

`version/nexus` (see [[Nexus]]), `version/d-3d-game` (see [[Halfpipe Game]]) and `version/e-2d-game` (see [[Counter Game]]) are deliberate exceptions to steps 2–3: they are manual entry points, not rotation options, so they do **not** go in the `VERSIONS` array — only in `ROUTABLE`. All three are live, each reached by an explicit link rather than a `VersionSwitcher.astro` rotation entry.
