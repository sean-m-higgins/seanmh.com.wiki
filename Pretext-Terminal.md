# Pretext in the Terminal Version

The `version/c-terminal` branch uses [Pretext.js](https://pretextjs.dev/) (`@chenglou/pretext`) to drive the line-by-line typewriter reveal of the paragraph output under each `cat ...` command. Pretext is a ~15KB zero-dependency library that measures and lays out multiline text through pure arithmetic — no `getBoundingClientRect`, no reflow.

## Why

Previously only the `$ command` lines typed out; output paragraphs appeared instantly, which broke the terminal illusion. To type output line-by-line convincingly, we need exact line break points ahead of time so the reveal animation can draw into pre-sized rows without the browser re-wrapping underneath us. That is exactly what Pretext gives us.

## How it works

All the logic lives in the inline `<script>` at the bottom of `src/pages/index.astro`.

1. **Mark paragraphs.** Every prose `<p>` the effect should apply to carries a `data-pretext` attribute (`about.txt` paragraphs and each experience/education description). A global style hides `[data-pretext]` until the script upgrades it, to avoid a flash of native-wrapped text.
2. **Wait for fonts.** `document.fonts.ready` is awaited before measuring, so Pretext lays out against the actual JetBrains Mono / Inter glyphs rather than a fallback.
3. **Layout once per paragraph.** For each `[data-pretext]`, the script reads `clientWidth` and the computed font shorthand, then calls `prepareWithSegments(text, fontSpec)` + `layoutWithLines(prepared, width, lineHeight)`. The canonical trimmed text is cached on `dataset.pretextText` so later re-layouts have a stable source.
4. **Rewrite as per-line spans.** The paragraph's children are replaced with one `<span class="pretext-line">` per computed line, each set to `display: block` with a `min-height` of one line. Spans start empty.
5. **Type in sequence.** Commands type at 30ms/char. When a command finishes, its block's output spans type at 8ms/char. Blocks run sequentially so later commands wait for earlier outputs. Active `setInterval` IDs are stored per-paragraph in a `WeakMap` so resize can cancel them.
6. **Accessibility.** Each paragraph keeps an `aria-label` with the full text and the per-line spans are `aria-hidden`, so screen readers see one coherent paragraph.

## Responsive re-layout

Because wrapping was taken away from the browser, the script owes it back on resize. A `requestAnimationFrame`-debounced `resize` listener re-runs Pretext for every `[data-pretext]` with the new width and rewrites the spans fully filled. Paragraphs mid-reveal have their active intervals cancelled and snap to complete — the user is actively interacting with the window, so finishing instantly is the right call.

## Files touched

- `package.json` — adds `@chenglou/pretext`
- `src/pages/index.astro` — tags paragraphs with `data-pretext`, contains the full animation + resize script, and a small `<style is:global>` that hides `[data-pretext]` pre-hydration

## Bundle cost

~14KB gzipped added to the index page script.

## Scope

Terminal version only. The scroll and card versions are unchanged — they have almost no multiline prose, so Pretext would be decorative there rather than useful.
