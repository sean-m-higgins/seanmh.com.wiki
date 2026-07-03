# Pretext in the Terminal Version

The `version/c-terminal` branch uses [Pretext.js](https://pretextjs.dev/) (`@chenglou/pretext`) for the line-by-line typewriter reveal in the **boot sequence**. After boot, the page hands off to the real command engine documented in [[Terminal Command Engine]].

Pretext is a small zero-dependency library that measures and lays out multiline text through arithmetic rather than repeated DOM measurement.

## Why

The terminal illusion needs output prose to type line-by-line without the browser re-wrapping text underneath the animation. Pretext lets the page compute exact line breaks ahead of time, write fixed-height line spans, and then reveal characters into those spans.

## Current Scope

Pretext applies only to elements marked with `data-pretext` in the boot sequence, currently the `cat about.txt` prose. Earlier versions also typed many experience/education detail blocks during boot; the interactive upgrade moved those details behind real `cat experience/<id>` and `cat education/<id>` commands instead.

Live command output after boot does **not** use Pretext. It is rendered directly by the command engine into `#terminal-live-region`.

## How it works

All the logic lives in the inline `<script>` at the bottom of `src/pages/index.astro`.

1. **Mark paragraphs.** Boot prose paragraphs carry `data-pretext`. A global style hides `[data-pretext]` until the script upgrades it, avoiding a flash of native-wrapped text.
2. **Wait for fonts.** `document.fonts.ready` is awaited before measuring, so Pretext lays out against the actual JetBrains Mono / Inter glyphs rather than a fallback.
3. **Layout once per paragraph.** For each `[data-pretext]`, the script reads `clientWidth` and the computed font shorthand, then calls `prepareWithSegments(text, fontSpec)` + `layoutWithLines(prepared, width, lineHeight)`. The canonical trimmed text is cached on `dataset.pretextText` so later re-layouts have a stable source.
4. **Rewrite as per-line spans.** The paragraph's children are replaced with one `<span class="pretext-line">` per computed line, each set to `display: block` with a `min-height` of one line. Spans start empty.
5. **Type in sequence.** Boot commands type at `18ms` per character; Pretext output types at `3ms` per character. Blocks run sequentially so later commands wait for earlier outputs.
6. **Accessibility.** Each paragraph keeps an `aria-label` with the full text and the per-line spans are `aria-hidden`, so screen readers see one coherent paragraph.

## Responsive re-layout

Because wrapping was taken away from the browser, the script owes it back on resize. A `requestAnimationFrame`-debounced `resize` listener re-runs Pretext for every `[data-pretext]` with the new width and rewrites the spans fully filled. Paragraphs mid-reveal have their active intervals cancelled and snap to complete — the user is actively interacting with the window, so finishing instantly is the right call.

Terminal maximize/restore dispatches a synthetic `resize` event because changing `.terminal-window` width does not always fire a native resize. See [[Terminal Window Controls]].

## Reduced Motion

When `prefers-reduced-motion: reduce` is enabled, the script skips typewriter delays and fills the boot text immediately. The live prompt is then enabled without waiting for the full animation schedule.

## Files touched

- `package.json` — includes `@chenglou/pretext`.
- `src/pages/index.astro` — tags boot paragraphs with `data-pretext`, contains the boot animation, Pretext layout/re-layout code, and the live command engine.

## Bundle cost

Pretext contributes to the terminal page's client script only. The scroll and card versions do not import it.

## Scope

Terminal version only. The scroll and card versions are unchanged.
