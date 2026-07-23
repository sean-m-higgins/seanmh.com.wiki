# Intro Loader

`version/a-scroll` opens with a brief boxing intro: two silhouette boxers spar, the left one lands a finishing jab that knocks the right one back, then the panel wipes up to reveal the page. It's a nod to Sean's boxing hobby and a signature "title card" moment (in the spirit of landonorris.com's initials loader).

## Files

| File | Role |
|---|---|
| `src/components/Sparring.astro` | The two boxer silhouettes + the sparring loop (SVG + scoped CSS) |
| `src/components/Loader.astro` | The full-screen overlay that centers the sparring and wipes up |
| `src/layouts/BaseLayout.astro` | Renders `<Loader />` first in `<body>`, the inline reveal script, and the no-JS `#loader` hide |
| `src/styles/global.css` | The `.loader-finish` "finishing jab" keyframes (`loader-jab-land`, `loader-recoil`) |

## The boxers (`Sparring.astro`)

Pure SVG in a `240×150` viewBox, one color = silhouette (uses `currentColor`, so it adapts to light/dark) with **red gloves** (`#ef4444`). Each boxer is filled forms — a V-shaped torso path, round head, capsule limbs (round-capped strokes) in a wide stance with planted feet, rear glove up in guard, lead glove forward. The lead-arm groups (`.jab-l` / `.jab-r`) are what extend on a jab.

Loop (CSS, `prefers-reduced-motion: no-preference` only): both boxers bob (`spar-bob`, out of phase), their shadows squash in sync, and they trade jabs (`spar-jab-l` / `spar-jab-r`, offset by half the cycle). Reduced motion → a static guard pose.

`Sparring.astro` is currently used **only** by the loader (it was prototyped inline in About first, then moved).

## The overlay & reveal (`Loader.astro` + BaseLayout script)

- `#loader` is a `fixed inset-0 z-[100]` panel (`bg-white dark:bg-[#0a0a0a]`) centering the sparring. It transitions `transform` and, on `.loader-done`, slides up (`translateY(-100%)`).
- The inline reveal script (runs before paint, right after the loader markup):
  1. **Skips entirely** on `prefers-reduced-motion: reduce` (removes `#loader` immediately). No-JS is handled by a `<noscript>` rule that sets `#loader { display: none }`.
  2. After ~1050ms, calls `done()`: adds `.loader-finish` (the finishing jab), ~230ms later adds `.loader-done` (the wipe), then removes the element.
  3. Clicking the loader skips straight to `done()`.
- **Finishing jab** (`global.css`, keyed off `#loader.loader-finish`): the left boxer's `.jab-l` throws a big `loader-jab-land`, the right `.boxer-r` plays `loader-recoil` (shoved back + tilted), and the bob/other-jab loops pause — a held freeze-frame while the panel wipes.

Total ~1.3s from load to fully revealed (sped up ~25% from the first cut).

## Behaviour decisions

- **Shows on every load** — the once-per-session `sessionStorage` gate was intentionally removed; the site is low-traffic and a refresh replaying the intro is preferred. (Because it fires on every full load, it will also show on a version-switch arrival into a-scroll, briefly covering that morph — a known, accepted trade-off.)
- **No monogram / progress bar** — an earlier version had an "SH" monogram and a filling progress line; both were removed to leave just the centered animation.
