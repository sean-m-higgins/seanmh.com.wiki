# Scroll Experience

`version/a-scroll` is the scroll-driven cinematic version: a pinned hero scene, scroll-linked section reveals, and a timeline that draws as you read. Full phase plan: `plans/scroll-experience-plan.html` on `main`.

## Stack

- **GSAP** (ScrollTrigger + SplitText — free since the Webflow acquisition) for pinning, scrubbing, and reveals.
- **Lenis** for smoothed scrolling, bridged into ScrollTrigger via the GSAP ticker.
- Both are dependencies of the `version/a-scroll` branch only.

## File layout

| File | Role |
|---|---|
| `src/scripts/scroll.ts` | The single motion module: `initScroll()` / `destroyScroll()`, all scenes and reveals |
| `src/styles/scroll.css` | Lenis required styles, scroll progress bar, magnetic-element transition override |
| Components | Carry `data-*` hooks only (`data-hero-*`, `data-sh-*`, `data-about-*`, `data-exp-*`, `data-contact-line`, `data-magnetic`) — no animation logic in markup |

`BaseLayout.astro` calls `initScroll()` on load and `astro:page-load`, and `destroyScroll()` on `astro:before-swap`.

## Scenes

- **Foundation:** Lenis smooth scroll; same-page anchor clicks routed through `lenis.scrollTo` with the −80px fixed-nav offset; a 2px accent scroll-progress bar (top of viewport).
- **Hero (desktop ≥768px):** section pins for 140vh while scroll scrubs the scene — greeting/CTA/title/tagline parallax away at staggered rates, the SplitText'd name spreads its letters and scales to 0.94 before fading, gradient orbs drift oppositely for depth, and a scroll cue fades on first movement. Small screens skip the pin (cue fade + orb drift only) via `gsap.matchMedia`.
- **Sections (fire once, never re-hide):** headings mask up with an accent rule drawing left→right; the About headshot clip-path-wipes in with a gentle parallax drift; About copy reveals line-by-line (SplitText `autoSplit` + `mask: "lines"`, re-splits on resize); each Experience rail segment draws with scroll (scaleY scrub) while dots pop and content rises; Contact's oversized display line masks up; the submit button is magnetic on `(hover: hover) and (pointer: fine)`.

## Hard rules

- **Reduced motion is a hard off-switch:** `initScroll()` returns early on `prefers-reduced-motion: reduce` — native scrolling, no Lenis, no pins, no hidden states. All initial hidden states are applied from JS (never CSS), so no-JS visitors also see fully static content.
- **Switcher-kit compatibility:** `VersionSwitcher.astro` / `transitions.css` stay byte-identical across branches — a-scroll's effect styles live in `scroll.css`. The hero headline keeps `vt-sean-name vt-skip-intro`; on a version-switch arrival the kit's `.vt-arrived` rule zeroes the intro animation durations, `animationend` still fires, and the scrub takes over normally.

## Gotchas (learned the hard way)

- **GSAP start-value capture vs. CSS intros:** `.to()` tweens capture start values at first render, which happens while the CSS intro still has elements at `opacity: 0`. Every tween that touches an intro-animated element must be `fromTo` with explicit start values.
- **CSS intro `forwards` fill outranks GSAP inline styles**, and `.animate-fade-in` itself sets `opacity: 0` — so the class is removed on `animationend` before GSAP owns the element.
- **`transition-all` fights per-frame GSAP writes:** a CSS transition on `transform` restarts every frame and turns the magnetic pull into a slow crawl. `scroll.css` limits `[data-magnetic]` transitions to color/shadow properties.
- **Headless automation cannot render cross-document view-transition arrivals** — `requestAnimationFrame` freezes on the arrived page even on unmodified versions, so the dial morph must be smoke-tested in real Chrome (build all versions, `scripts/dev-proxy.mjs`, flip the dial at `localhost:8787`).

## Status

S1–S3 shipped (motion foundation, pinned hero, section choreography). Remaining: S4 signature pinned story (blocked on content — stats or project entries), S5 polish pass (velocity accents, skills marquee, nav behavior, full QA matrix).
