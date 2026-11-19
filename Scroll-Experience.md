# Scroll Experience

`version/a-scroll` is the scroll-driven cinematic version: a pinned hero over a live constellation background, scroll-linked reveals that play and reverse, an expanded About with a leaning art gallery and Sunny cameos, handwritten testimonial notes tucked into section whitespace, and a boxing intro loader. Full phase plan: `plans/scroll-experience-plan.html` on `main`.

Distinct features have their own pages: [[Intro Loader]] (the boxing sparring loader) and [[Hero Constellation]] (the particle-network background).

## Stack

- **GSAP** (ScrollTrigger + SplitText — free since the Webflow acquisition) for pinning, scrubbing, and reveals.
- **Lenis** for smoothed scrolling, bridged into ScrollTrigger via the GSAP ticker.
- Both are dependencies of the `version/a-scroll` branch only.

## File layout

| File | Role |
|---|---|
| `src/scripts/scroll.ts` | The single motion module: `initScroll()` / `destroyScroll()`, all scenes and reveals |
| `src/styles/scroll.css` | Lenis required styles, scroll progress bar, magnetic-element transition override, magnetic capture ring |
| `src/styles/global.css` | `--font-handwriting` (Caveat) theme token, page-level `overflow-x-clip`, loader finish keyframes |
| `src/content/about.ts` | a-scroll-only content: `currentFocus`, `differentiators` (Highlights), `testimonials` (quotes) |
| Components | Carry `data-*` hooks (`data-hero-*`, `data-sh-*`, `data-about-*`, `data-currently`, `data-art`, `data-exp-*`, `data-highlight`, `data-quote`, `data-table-photo`, `data-sunny-cute`, `data-sunny-spin`, `data-boxing`/`data-glove`, `data-contact-line`, `data-magnetic`, `data-film-*`) — no animation logic in markup |

`BaseLayout.astro` calls `initScroll()` on load and `astro:page-load`, and `destroyScroll()` on `astro:before-swap`. Fonts include **Caveat** (handwriting) alongside Inter and JetBrains Mono.

## Scenes

- **Foundation:** Lenis smooth scroll; same-page anchor clicks routed through `lenis.scrollTo` with the −80px fixed-nav offset; a 2px accent scroll-progress bar (top of viewport).
- **Hero (desktop ≥768px):** a [[Hero Constellation]] canvas sits behind the content and fades on scroll; the section pins for 140vh while scroll scrubs the scene — greeting/CTA/title/tagline parallax away at staggered rates, the SplitText'd name spreads its letters and scales to 0.94 before fading, gradient orbs drift oppositely for depth, and a scroll cue fades on first movement. Small screens skip the pin (cue fade + orb drift only) via `gsap.matchMedia`.
- **Section reveals (reversible):** headings mask up with an accent rule drawing left→right; the About headshot clip-path-wipes in with a gentle parallax drift; About copy reveals line-by-line (SplitText `autoSplit` + `mask: "lines"`, re-splits on resize); the "Currently" callout and Highlights cards rise in staggered; each Experience rail segment draws with scroll (scaleY scrub) while dots pop and content rises; Contact's oversized display line masks up. Pointer interactions (magnetics, name repulsion) are covered below.

### Reveals reverse — they no longer fire once

Every enter-reveal uses `toggleActions: "play none none reverse"`, so it plays on the way down and **reverses on the way back up**, then replays on re-entry. Scrub-driven effects (hero pin, the Experience rail draw, the headshot parallax) reverse by nature. Initial hidden states are still applied from JS (never CSS) so no-JS / reduced-motion visitors see everything.

## About section content

- **"Currently" callout** (`data-currently`): accent-bordered panel with an oversized lead sentence highlighting the current Auth Server role. Copy in `about.ts` `currentFocus`.
- **Leaning art gallery:** four original paintings (`flower`/`orange` left, `space`/`red` right) flank the hobbies paragraph in a 3-column grid. On desktop they sit in the side columns; on mobile the grid goes **full-bleed** (`-mx-6`) and the paintings shrink and bleed off the screen edges, clipped by `overflow-hidden`. Each slides in from its side on scroll (`data-art`). Decorative (`alt=""`, `aria-hidden`) with one `sr-only` description.
- **Coffee table + Sunny:** a photo of a hand-built table (`data-table-photo`) with `sunny.png` cut-out overlaid so the cat reads as lounging under it.
- **Boxing glove microinteraction:** "boxing ring" (`data-boxing`) gets a red-glove underline and a 🥊 (`data-glove`) that throws a GSAP jab when the line scrolls in and again on hover.

## Highlights & Experience

- **Highlights** (`Differentiators.astro`, `#highlights`): 7 numbered differentiator cards from `about.ts`, staggered reveal, in a 2-col grid. The empty final grid cell holds an embedded quote; `sunny-face` peeks in at the left edge (xl only).
- **Experience** (`experience.ts`): the entry schema changed from `description: string` to `highlights: string[]` — each role renders a bulleted list. A slowly rotating `sunny-red` sits centered below the two columns; the Experience→Highlights padding is trimmed (`pb-8` / `pt-8`) so the taller Education column doesn't leave a big gap.

## Handwritten testimonial notes

Testimonials render as tilted, off-center **handwritten notes** (Caveat, accent "ink"), not centered blocks.

- `QuoteNote.astro` — the bare note: `align` (left/right tuck), optional `wide`, and resting tilt via the standalone CSS `rotate` property so it composes with GSAP's transform instead of being overwritten. Reveal via the `[data-quote]` hook (fade + rise, reversible).
- `Quote.astro` — the standalone interstitial wrapper (negative margins pull it into neighbouring sections' padding; `wide` + `flushBottom` options).
- **Placement fills real dead space:** the featured Tech Lead quote is a wide, right-aligned note after About sitting flush against the Experience heading; the Sr. Tech Lead and R1 RCM notes fill the whitespace under the Education column; the Product Owner note drops into the empty Highlights grid cell; the Innersource note leans against the right of the Contact form inputs.

## Sunny decorations

Five Sunny photos beyond the headshot: on the table (`sunny.png`), curled beside the Contact title (`sunny-cute`, scroll-reveal via `data-sunny-cute`), leaning on the contact form inputs (`sunny-wall`), a close-up at the Highlights left edge (`sunny-face`), and a rose-tinted one rotating slowly below Experience (`sunny-red`, `data-sunny-spin` → CSS spin in `scroll.css`). Edge/margin decorations are gated `xl:block` (only where the centered `max-w-4xl` sections leave real margin); in-flow ones (`sunny-cute`, `sunny-red`) show at all sizes.

## Sunny film coda

Added November 19, 2026. After Contact, a coda (`SunnyFilm.astro`, `#sunny`) plays the feather-leap loop from the [[Films]] version's `sunny` and links to `/films/sunny/`. The loop and its poster are copied into `public/media/` (`sunny-loop.mp4`, 160 KB), not loaded from `/films/`.

- **Separator:** the feather wand from the loop. Its string (an SVG path with `pathLength="1"`) draws in from off the right edge as you scroll (`data-film-string`, scrubbed `stroke-dashoffset` tweened as an attribute so it doesn't snap), and a felt lure drops onto its end once the line is about 96% drawn (`data-film-lure`), then sways (`data-lure-sway`, CSS in `scroll.css`). There are separate wide and phone compositions so the stroke keeps its weight.
- **Film:** the frame (`data-film-frame`) is uncovered bottom-up with a `clip-path` inset, leaving room for its coral glow. The video autoplays muted and loops.
- **Reduced motion:** the loop does not autoplay; it holds the first frame and shows controls. The string is simply drawn and the lure hangs still. Without JavaScript everything is visible and the loop autoplays.

The same change removed the footer's Nexus link; the footer now links only to the System blueprint (`/systems/`). Nexus is still reachable from the dial's launcher.

## Pointer interactions

Both effects are gated on `(hover: hover) and (pointer: fine)` and sit behind the reduced-motion off-switch. Neither element enters normal flow, so neither can shift layout.

### Magnetic capture (`setupMagnetic`)

Attraction is a **proximity field, not a hover state**. An earlier version keyed off `pointerenter`, which by definition only fires on contact — nothing magnetic about it.

- **Targets** (`[data-magnetic]`): the hero CTA, the three Contact social icons, and the Contact submit button.
- **Engagement:** distance is measured to the element's *rect*, not its centre, so a 132px-wide button and a 36px icon engage at the same visual distance. Within `MAGNET_RANGE` = 115px the nearest target leans toward the pointer by `MAGNET_PULL` = 0.32 of the pointer's offset from centre, scaled by proximity.
- **The ring:** one shared `.magnetic-ring` node, created by JS so touch and no-JS visitors never receive it, positioned `absolute` in **document** coordinates so it stays aligned through Lenis scrolling without recomputing on scroll. It fades up on approach and tightens from `scale` `RING_LOOSE` = 1.16 to 1 on arrival.
- **Cost:** the `pointermove` handler only stores coordinates. All measurement happens once per frame on the ticker GSAP already runs for Lenis, so a burst of pointer events costs at most one layout read per frame — and nothing at all when the pointer is idle.
- **Visibility:** targets are skipped via `checkVisibility({ opacityProperty: true })`, which keeps the ring off the hero CTA once the pinned timeline has faded it out.

### Hero name repulsion (`setupNameRepel`)

The hero name's letters lean away from the pointer (`REPEL_RADIUS` = 150px, `REPEL_STRENGTH` = 26px) and settle back.

- **Why the letters have an inner `<span>`:** the pinned timeline already animates `x` on each SplitText char (the spread-apart). Repulsion therefore translates a nested span instead, so the two effects **compose through nested transforms rather than overwriting one property**. `SplitText.revert()` restores the original markup and drops the spans with it.
- **Only at rest:** repulsion runs only while `scrollY < REPEL_MAX_SCROLL` (12px). Past that the pinned timeline is scrubbing the same letters and owns their layout, which would make the cached letter positions meaningless.
- **Cached centres:** letter positions are measured lazily and invalidated on scroll and resize, so `pointermove` never reads layout.

## Hard rules

- **Reduced motion is a hard off-switch:** `initScroll()` returns early on `prefers-reduced-motion: reduce`; the constellation, loader, and CSS spin/jiggle are each gated too. Native scrolling, no hidden states — everything static and visible.
- **No horizontal scroll from bleed:** `<html>` and `<body>` carry `overflow-x-clip` so the edge-bleeding paintings and cats (and any decoration that overshoots the viewport around ~1280px) can never produce a horizontal scrollbar.
- **Switcher-kit compatibility:** `VersionSwitcher.astro` / `transitions.css` stay byte-identical across branches — a-scroll's effect styles live in `scroll.css` / `global.css`. The hero headline keeps `vt-sean-name vt-skip-intro`; on a version-switch arrival the kit's `.vt-arrived` rule zeroes the intro animation durations, `animationend` still fires, and the scrub takes over.
- **Content-contract divergence:** `about.ts` is a-scroll-only, and `experience.ts` changed its schema (`description` → `highlights[]`). Both diverge from `b-card` / `c-terminal`; those branches keep the old shape. Re-syncing this content to other versions is a manual port, not a cherry-pick.

## Gotchas (learned the hard way)

- **GSAP start-value capture vs. CSS intros:** `.to()` tweens capture start values at first render, which happens while the CSS intro still has elements at `opacity: 0`. Tweens that touch intro-animated elements must be `fromTo` with explicit start values.
- **CSS intro `forwards` fill outranks GSAP inline styles**, and `.animate-fade-in` itself sets `opacity: 0` — so the class is removed on `animationend` before GSAP owns the element.
- **Tilt via the standalone `rotate` property, not `transform`:** a resting tilt set with `transform: rotate()` (or Tailwind's transform-based rotate on older setups) gets overwritten by GSAP's transform. Use the CSS `rotate:` property (inline) so it composes with GSAP's translate/scale, and it survives reduced-motion (pure CSS).
- **`transition-all` fights per-frame GSAP writes:** a CSS transition on `transform` restarts every frame and turns the magnetic pull into a slow crawl. `scroll.css` limits `[data-magnetic]` transitions to color/shadow properties.
- **`gsap.getProperty(el, "x")` returns a *string* (`"0px"`), not a number.** Casting it to `number` in TypeScript compiles fine and then silently yields `NaN` on the first arithmetic — which zeroes offsets without throwing. `transformOffset()` in `scroll.ts` parses it; use that helper rather than the raw call.
- **Never mix `gsap.set()` and `quickTo` on the same transform property.** Doing so drops whichever property the other one owns — the capture ring's `opacity` animated correctly while its `scale` stayed frozen at its `set()` value. Everything the ring animates now goes through a single `set()` per frame, and the ring is placed on the element's *rendered* lean (`transformOffset`) rather than racing it with a second tween.
- **The GSAP ticker sleeps while the tab is hidden**, and CDP-injected pointer events do **not** foreground a tab. Automated checks of any quickTo/ticker-driven effect will read frozen mid-transition values unless the batch ends in a screenshot or zoom, which is what actually forces a render. Several "bugs" here were this artifact.
- **Headless automation cannot render cross-document view-transition arrivals** — `requestAnimationFrame` freezes on the arrived page even on unmodified versions, so the dial morph must be smoke-tested in real Chrome (build all versions, `scripts/dev-proxy.mjs`, flip the dial at `localhost:8787`). Modern **Google Chrome** works headless for everything else; the bundled old Chromium (v100) mangles Tailwind 4 CSS.

## Status

S1–S3 shipped and heavily extended: motion foundation, pinned hero + constellation (now with a [[Hero Constellation]] click impulse), reversible section choreography, proximity magnetics with a capture ring, hero name repulsion, expanded About (art gallery, Sunny cameos, boxing glove), Highlights, multi-bullet Experience, handwritten quote notes, and the boxing [[Intro Loader]]. Remaining from the plan: S4 signature pinned story (stats or project strip) and S5 polish (velocity accents, skills marquee, active-section nav, full cross-browser QA).
