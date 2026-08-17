# Hero Constellation

A light particle-network ("constellation") background that sits behind the hero on `version/a-scroll`: nodes drift, link to nearby neighbours and to the cursor on hover, **kick outward when the hero is clicked**, and the whole thing fades out as the page scrolls.

## File

`src/components/Constellation.astro` — a `<canvas data-constellation>` plus a self-contained script. Rendered inside `Hero.astro` as the first child, `absolute inset-0 -z-10 h-full w-full pointer-events-none` (behind the hero content and the gradient orbs; never catches pointer events).

## How it works

- **Nodes:** `~(w·h)/16000` particles (clamped 24–72), each drifting at a slow random velocity and bouncing off the canvas edges.
- **Links:** every frame it draws lines between particles within `LINK` = 130px, alpha proportional to closeness; and, on hover, lines from particles within `MOUSE` = 170px to the cursor, plus a gentle attraction of those particles toward it.
- **Colour:** accent indigo — `99,102,241` in light, `129,140,248` (accent-light) in dark, read from the `.dark` class each frame.
- **Fade on scroll:** `opacity = max(0, 1 − scrollY / (heroHeight·0.55))`, so it's full at the top and gone shortly into the scroll — complementing the pinned-hero scrub.
- **Cursor tracking:** a window `pointermove` listener maps to canvas coordinates (`mouse.active` only inside the canvas bounds); `pointerleave` deactivates.
- **Canvas crispness:** sized to `devicePixelRatio` (capped at 2) with a matching `ctx.setTransform`.

## Click impulse

Clicking anywhere in the hero pushes a shockwave across the field. This is the one part of the constellation that responds to input rather than merely acknowledging it.

- **The wave:** a click pushes `{x, y, r: 0, life: 1, flash: 1}` onto a `waves` array (max 4). Each frame the front expands by `WAVE_SPEED` = 6.4px and `life` decays by `WAVE_DECAY` = 0.008, so a wave lives ~125 frames.
- **The kick:** only nodes within `WAVE_BAND` = 52px of the front are pushed, scaled by how close they are to it and by the wave's remaining `life`. That band is what makes it read as a ring crossing the field rather than everything moving at once.
- **Two velocities:** each particle carries its permanent drift (`vx/vy`) *and* a transient impulse (`ix/iy`) that damps at `IMPULSE_DAMP` = 0.94 per frame. Position advances by the sum. This is why the field always settles back to its original drift instead of accumulating energy — and why a bounce clamps the particle back inside the canvas *and* halves its impulse, since flipping `vx` alone can't recover a node a hard kick threw off-canvas.
- **Heat:** swept nodes take a `heat` value (decaying at 0.94/frame) that drives their radius, their links' `lineWidth`, and a colour swap to `hot`. Because a flare has to stay visible on both grounds, `hot` moves in opposite directions per theme: `224,231,255` (toward white) in dark, `67,56,202` (deeper indigo) in light.
- **Epicentre bloom:** a radial gradient at the click point on a much faster decay (`FLASH_DECAY` = 0.055) — it reads as the strike, and is gone long before the front is.
- **The front itself:** drawn as a glowing arc (`shadowBlur` scaled by `life`). Without it the impulse reads as random scatter rather than a travelling wave. Glow is applied only to these few strokes, never to the per-particle passes.
- **Pointer devices only:** the `pointerdown` listener is gated on `(hover: hover) and (pointer: fine)`, for the same reason as `pointermove` — on touch, `pointerdown` fires at the start of every scroll swipe, which would ripple the field each time someone tried to scroll.

## Performance & accessibility

- **Skipped for reduced motion** — bails before creating the context, so the click impulse never runs either.
- **Pauses when off-screen** — an `IntersectionObserver` on the canvas stops the `requestAnimationFrame` loop when the hero scrolls out of view and restarts it on the way back.
- **Skips drawing when faded** — when the scroll-fade opacity drops below `~0.01`, the loop keeps ticking but doesn't run the O(n²) link pass.
- **Idempotent init** — guarded by a `data-on` flag; re-inits on `astro:page-load` and tears down (loop, observer, listeners, in-flight waves) on `astro:before-swap`.
