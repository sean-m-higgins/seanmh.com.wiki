# Card Background

`version/b-card` renders a layered, interactive WebGL background behind the business card. It combines a faint topographic contour field with a field of thousands of particles that self-organize onto the nodal lines of Chladni plate resonance patterns. The effect is theme-aware, respects reduced motion, and falls back silently to the flat page background when WebGL is unavailable.

It is built with [three.js](https://threejs.org) and is self-contained in a single component. three.js runs **client-side only** — the import lives in a bundled Astro `<script>`, so it never executes in the Cloudflare Worker SSR path (verify: `three` does not appear in `dist/_worker.js`).

## Files

| File | Role |
|---|---|
| `src/components/CardBackground.astro` | The entire feature: the `<canvas>`, the reset `<button>`, and one bundled `<script>` holding the scene, both layers' GLSL shaders, the particle simulation, interactions, and lifecycle wiring. |
| `src/layouts/CardLayout.astro` | Imports `CardBackground` and renders it as the first child of `<body>`, before `<slot />`. |
| `package.json` | Adds `three` (dependency) and `@types/three` (dev dependency). |

The component is specific to `version/b-card` and is **not** part of the shared cross-version kit (unlike [[Version Switcher]]).

## Canvas and Compositing

The canvas is transparent and sits behind all page content:

```html
<canvas id="card-bg" class="pointer-events-none fixed inset-0 -z-10 h-full w-full" aria-hidden="true"></canvas>
```

Because the canvas is transparent (`WebGLRenderer({ alpha: true })`, clear alpha `0`), the `body` background color still shows through. This is deliberate: the existing `transition-colors duration-2000` on `body` keeps owning the light/dark background swap, and the WebGL layers only draw the contour lines and particles on top. It also means a WebGL failure leaves the normal flat background with no extra fallback logic.

Rendering is one `WebGLRenderer`, one `Scene`, one `OrthographicCamera`, and two objects drawn each frame:

| Layer | Object | Role |
|---|---|---|
| 1 | Fullscreen `PlaneGeometry(2,2)` mesh | Topographic contour shader |
| 2 | `THREE.Points` | Chladni resonance particles |

Both use `NormalBlending` with depth test/write disabled so they composite predictably in either theme.

## Layer 1 — Topographic Contours

A fullscreen fragment shader draws slowly breathing contour lines from 4-octave value-noise fbm, with a low-frequency domain warp so the "terrain" drifts. Contour bands come from `fract(noise * 9.0)`; lines are anti-aliased with `fwidth`. A center vignette (`guard`) fades the lines out toward the middle of the viewport so they never fight the card text. The guard's aspect correction is clamped to ≥ 1 (`ga = max(aspect, 1.0)`, used by both this shader and the particle vertex shader): on tall/narrow screens the guard becomes a card-shaped ellipse instead of a circle whose 0.55 radius would swallow the entire mid-height band — without the clamp, portrait phones showed a dim field everywhere and particles sliding sideways under tilt faded to ~5% alpha. Wide viewports are unaffected (`aspect > 1` already).

The contour lines are **neon green** to stand out against both backgrounds. See [Theme Reactivity](#theme-reactivity) for the exact colors.

## Layer 2 — Chladni Resonance Particles

Particles descend the gradient of a Chladni plate standing-wave function so they collect on its nodal lines — the same figures sand forms on a vibrating plate. The simulation runs on the **CPU**, writing into a `DynamicDrawUsage` position buffer each frame; at 4,000–16,000 particles this is well under a millisecond, and the gradient is computed analytically (no field sampling).

For pattern `(n, m)` and sign `s`:

```
C(x,y)  = sin(πn·x)·sin(πm·y) + s·sin(πm·x)·sin(πn·y)
F       = −C · ∇C · k          (pulls particles onto the nodal lines where C = 0)
```

- **Count** scales with viewport area (`innerWidth · innerHeight / 120`, clamped to 4,000–16,000), fixed at init.
- **Morphing:** each pattern holds 15–25s, then crossfades over 5s to the next pattern drawn from a pool of `(n, m)` pairs with a random sign. Both `C` and `∇C` are blended during the crossfade so the nodal lines migrate smoothly.
- **Integration** uses velocity with damping, a small random jitter, and soft springs at the `[0,1]` edges. Because the domain boundary is itself a nodal line, particles also trace a hand-drawn-looking border around the viewport.

The particles keep the site's **indigo accent** color (distinct from the green contours).

## Interactions

### Cursor repulsion

On fine pointers only (`(pointer: fine)`), the cursor acts as a smoothed repulsor that gently pushes nearby particles aside. Touch devices get no cursor force — the pattern morphing and bowing already provide life.

### Bow the plate (press and hold)

Pressing and holding anywhere on the background (except on links/buttons) "bows" the plate: the resonance order sweeps upward. Crucially, `(n, m)` glide through **non-integer** values while held, so the nodal lines migrate continuously through higher-order figures, and the plate jitter increases (as if vibrating harder). On release it settles to the nearest integer mode and resumes the normal morph schedule. This is the primary interaction available to touch users.

Because the interaction is a *hold* (not a tap) and intentionally subtle, a faint monospace hint — *"press & hold anywhere, then watch"* — sits at the bottom-left (`#bg-hint`). Like the reset button it is `hidden` in markup and only revealed when the particle layer initializes (so it stays hidden under reduced motion / no WebGL). It fades out over 1s the first time a hold lasts at least 1.2s, retiring itself once the user has demonstrably found the gesture; a quick stray tap does not dismiss it.

### Tilt gravity (touch devices)

On coarse pointers (`(pointer: coarse)`) the device's orientation sensor adds a **gravity bias** to every particle's force, so the field slides "downhill" as the phone tilts — the beads pour off the nodal lines and resettle when it is leveled. The tilt is measured **relative to the neutral angle the phone was held at** when tracking began (the first sensor reading is captured as the baseline), so it responds to how you move the phone rather than to absolute vertical. Full strength is reached at 25° of tilt (`TILT_MAX_DEG`), smoothed with a 0.25s time constant, and `screen.orientation.angle` is used to remap the axes in landscape.

iOS gates the orientation sensor behind `DeviceOrientationEvent.requestPermission()`, which must be triggered by a **direct tap**. So where that API exists, an explicit *"tap to enable tilt"* button (`#bg-tilt`, bottom-center) is revealed and its click makes the request — the tap is the user gesture iOS requires. On grant the button fades out and the sensor listener attaches; if the request is denied (or iOS *Settings › Safari › Motion & Orientation Access* is off, which rejects it silently), the button text changes to point the user there instead of failing invisibly. Other devices (Android, etc.) need no permission and enable the listener immediately with no button. The feature is touch-only (desktop never sees the button or a prompt) and is skipped under reduced motion.

> An earlier version requested permission silently on the first background press; because iOS rejects the request when the motion toggle is off (and the failure was swallowed), tilt could stay off with no feedback. The explicit button replaced that.

Once tilt has been enabled (after the iOS grant, or immediately on Android), a **tilted-phone toggle button** (`#bg-tilt-toggle`) appears in the bottom-right cluster, left of the reset button. Tapping it detaches the sensor listener and eases the gravity bias back to zero through the existing smoothing (no snap); the icon dims and `aria-pressed` flips. Tapping again re-attaches and **recalibrates neutral to the current grip** — no re-permission is needed on iOS within the session.

### Reset button

A small circular-arrow button (`#bg-reset`) sits at the bottom-right, just left of the theme toggle. Clicking it restores every particle to its **original load position** and zeroes velocities; the field then re-converges to the current pattern. A snapshot of the load-time positions is taken once at init.

The button is `hidden` in markup and only revealed when the particle layer successfully initializes, so it stays hidden under reduced motion or when WebGL is unavailable. Its style matches the [[Version Switcher]]/theme-toggle icon-button aesthetic.

### Constellation twinkle

Particles slowly shimmer with a rare sharp glint (both keyed off a per-particle random seed, computed in the vertex shader). Particles sitting at **nodal intersections** — where both `C` and `∇C` approach zero — brighten and enlarge as "anchor stars," making the dark theme read like a living star chart.

## Theme Reactivity

A `MutationObserver` watches the `dark` class on `<html>`. When the theme flips, the WebGL colors lerp over **2000ms** to match the CSS `transition-colors duration-2000` on `body`, so the background and the WebGL layers change together with no flash.

| | Contour (neon green) | Particles (indigo) |
|---|---|---|
| **Dark** | `#39ff14`, α 0.20 | `#818cf8`→`#6366f1`, α 0.55 |
| **Light** | `#00cc44`, α 0.34 | `#4f46e5`→`#334155`, α 0.40 |

Light theme uses a deeper green and higher alpha so the lines keep contrast on white.

## Accessibility and Performance

- **`prefers-reduced-motion: reduce`** → a single static frame of the contour layer only. No particles, no animation loop; a theme change re-renders one frame with instant colors.
- **Tab visibility** → the `requestAnimationFrame` loop is cancelled when the tab is hidden and resumed on return (the frame-delta clamp absorbs the gap).
- **Device pixel ratio** is capped at 1.5.
- **WebGL failure** → renderer construction is wrapped in `try/catch`; on failure `init()` returns `null` and the transparent canvas leaves the flat CSS background untouched.
- **Resize** is handled without rebuilding particles.

The most-used feel constants (particle density, morph timing, cursor/bow strength, tilt strength and range, alphas) are plain `const`s at the top of the component script.

## Lifecycle

`init()` sets everything up and returns a teardown function. Following the same pattern as the theme toggle and [[Terminal Command Engine]]:

```js
let teardown = init();
document.addEventListener("astro:after-swap", () => { teardown?.(); teardown = init(); });
```

Teardown removes all listeners and the observer, cancels the animation frame, disposes the renderer/geometries/materials, and re-hides the reset button. Version switches use `data-astro-reload` full navigations (see [[Version Switcher]]), so this re-init is mostly defensive — but it matches the repo's convention and keeps the background correct if any in-page swap occurs.
