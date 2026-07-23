# Hero Constellation

A light particle-network ("constellation") background that sits behind the hero on `version/a-scroll`: nodes drift, link to nearby neighbours and to the cursor on hover, and the whole thing fades out as the page scrolls.

## File

`src/components/Constellation.astro` — a `<canvas data-constellation>` plus a self-contained script. Rendered inside `Hero.astro` as the first child, `absolute inset-0 -z-10 h-full w-full pointer-events-none` (behind the hero content and the gradient orbs; never catches pointer events).

## How it works

- **Nodes:** `~(w·h)/16000` particles (clamped 24–72), each drifting at a slow random velocity and bouncing off the canvas edges.
- **Links:** every frame it draws lines between particles within `LINK` = 130px, alpha proportional to closeness; and, on hover, lines from particles within `MOUSE` = 170px to the cursor, plus a gentle attraction of those particles toward it.
- **Colour:** accent indigo — `99,102,241` in light, `129,140,248` (accent-light) in dark, read from the `.dark` class each frame.
- **Fade on scroll:** `opacity = max(0, 1 − scrollY / (heroHeight·0.55))`, so it's full at the top and gone shortly into the scroll — complementing the pinned-hero scrub.
- **Cursor tracking:** a window `pointermove` listener maps to canvas coordinates (`mouse.active` only inside the canvas bounds); `pointerleave` deactivates.
- **Canvas crispness:** sized to `devicePixelRatio` (capped at 2) with a matching `ctx.setTransform`.

## Performance & accessibility

- **Skipped for reduced motion** — bails before creating the context.
- **Pauses when off-screen** — an `IntersectionObserver` on the canvas stops the `requestAnimationFrame` loop when the hero scrolls out of view and restarts it on the way back.
- **Skips drawing when faded** — when the scroll-fade opacity drops below `~0.01`, the loop keeps ticking but doesn't run the O(n²) link pass.
- **Idempotent init** — guarded by a `data-on` flag; re-inits on `astro:page-load` and tears down (loop, observer, listeners) on `astro:before-swap`.
