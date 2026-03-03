# Branching Strategy

## Branches

| Branch | Purpose | Deploys To |
|--------|---------|------------|
| `main` | Docs + worker.js (not deployed as a site) | — |
| `content` | Staging for content-only changes | — |
| `version/a-scroll` | Scrollable single-page portfolio | seanmh-scroll.pages.dev |
| `version/b-card` | Single-viewport digital business card | seanmh-card.pages.dev |
| `version/c-terminal` | Terminal/CLI-themed portfolio | seanmh-terminal.pages.dev |

## Content Contract

All versions share identical content files at these paths:

```
src/content/site.ts          # name, title, tagline, email, social links
src/content/experience.ts    # ExperienceEntry interface + experience array
src/assets/images/           # shared images (headshot, etc.)
```

These files are the **content contract** — identical across all version branches.

## Files That Differ Per Version

```
src/pages/          # each version composes its own pages
src/layouts/        # BaseLayout.astro / CardLayout.astro / TerminalLayout.astro
src/components/     # completely different per version
src/styles/         # different theme/typography per version
```

## Updating Content Across All Versions

Use cherry-pick (not merge) because version branches diverge heavily in components/layouts. Content-only commits cherry-pick cleanly since the content files are identical in path and structure.

```bash
# 1. Make changes on the content branch
git checkout content
# edit src/content/site.ts or src/content/experience.ts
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
# Keep src/content/ and src/assets/ untouched
# Push branch
```

Then in Cloudflare:
1. Create a new Pages project pointing to the new branch
2. Add the new version to the `VERSIONS` array in `worker.js`
3. Add it to the `VersionSwitcher.astro` component on all branches
