# Nexus

`version/nexus` is a fourth, standalone portfolio version: a 3D entry world where each of the other three versions is a floating portal in a starfield. It replaces the switcher entirely — there is no [[Version Switcher]] dial here, because the portals **are** the switcher. Clicking (or tabbing to and activating) a portal's label flies the camera through it and hands off to the router Worker via `/?v=<name>`, exactly like a normal version switch.

It is Tier 2 of `plans/next-level-plan.html` ("one signature interactive piece"), built with [three.js](https://threejs.org) — the same library [[Card Background]] uses on `version/b-card`, but here it's the entire page rather than a background layer.

> **Deployment status:** the branch is built and pushed (Astro 7, Node ≥22, matching the other version branches), and a local worktree exists at `../wt/nexus`, but the `seanmh-nexus` Cloudflare Pages project doesn't exist yet.
>
> **Routing decision:** nexus is **deliberately not** going into the `VERSIONS` array in `worker.js` — it will not be part of the random first-visit rotation like a-scroll/b-card/c-terminal. Instead it has a manual entry point: the liquid **NEXUS launcher** button in the shared [[Version Switcher]] kit (synced across all version branches), which links visitors from any version into the nexus via `/?v=nexus`. That button is **built and pushed** (see [[Version Switcher]] → Nexus launcher). What remains is the infrastructure that makes `/?v=nexus` actually resolve — see Remaining Setup below.

## Files

| File | Role |
|---|---|
| `src/pages/index.astro` | The entire page: header copy, the `<div id="nexus-scene">` mount point, HTML portal labels (real `<a>` links), the no-WebGL fallback panel, a `<noscript>` list, the entry veil, and the page's own `<style>` block. |
| `src/scripts/nexus.ts` | The scene: stars, portal geometry + shader, camera layout/fitting, pointer parallax, raycast hover, and the enter/navigate sequence. |
| `package.json` | Adds `three` (dependency) and `@types/three` (dev dependency). |
| `wrangler.jsonc` | Assets-only Cloudflare config (`name: seanmh-nexus`, static `dist/` — no Worker entry point, since this branch doesn't use the `@astrojs/cloudflare` adapter). |

`src/components/VersionSwitcher.astro` and `src/styles/transitions.css` still exist on this branch (inherited from `content`) but are **unused** — `index.astro` doesn't import `Navigation`/`Footer`/the switcher at all. This is a deliberate divergence from the [[Branching Strategy]] content contract, similar in spirit to `version/a-scroll`'s.

## Portals

Three portals, one per other version, defined as plain data in `nexus.ts`:

| Portal | Color | Shader mode | Represents |
|---|---|---|---|
| `a-scroll` | `#7c83ff` (indigo) | 0 — flowing sine waves | the cinematic scroll story |
| `b-card` | `#ff9e64` (orange) | 1 — drifting glowing tile grid | the tactile card gallery |
| `c-terminal` | `#3ddc84` (green) | 2 — falling glyph columns over scanlines | the working shell |

Each portal is a `THREE.Group` holding three meshes: a thin `TorusGeometry` ring (the rim), a fatter additive-blended torus (the glow), and a `CircleGeometry` disc running one shared GLSL fragment shader (`PORTAL_FRAG`) with a `uMode` uniform that branches between the three patterns. Building one shader with a mode switch — rather than three separate materials — keeps the per-portal cost to a handful of uniforms.

The disc shader also drives the **hover** and **enter** states:
- `uHover` (eased toward 0/1 based on raycast hit or label focus) brightens the pattern and boosts the portal's ambient light contribution.
- `uEnter` (eased 0→1 during the fly-through) mixes the color toward white and raises the rim alpha, so the portal "flares" as the camera passes through it.

A `1400`-point `THREE.Points` starfield is scattered on a spherical shell (radius 28–62 units) around the scene and drifts slowly (`stars.rotation.y += dt * 0.006`).

## Camera and Layout

`layout()` recomputes on every resize and picks between two arrangements based on aspect ratio:

- **Landscape/square (`aspect >= 0.9`):** portals sit in their authored arc positions (`position`/`rotationY` per portal), spread left-center-right with a slight rotation so the discs aren't perfectly frontal.
- **Portrait (`aspect < 0.9`):** portals stack vertically on the center line (`stackY = [3.7, -0.3, -4.3]`), rotation zeroed, scaled down to `0.72×`.

Either way, the camera's `z` distance is derived (not hardcoded) from the field of view and the portal spread, so the whole arrangement fits on screen: `baseCameraZ` is the larger of what's needed to fit the required half-width or half-height, clamped to `[9, 26]`.

Camera position (when idle) is `pointer.xy` scaled small plus `baseCameraZ`, always looking at a fixed `LOOK_TARGET` — this is what produces the parallax-on-mouse-move effect rather than true free camera movement.

## Enter Sequence

`beginEnter(index)`:

1. Sets `entering` to the chosen portal and stamps `data-entering` on both `#nexus-labels` and `<body>` — CSS fades out all labels and the header/footer copy so nothing overlaps the fly-through.
2. Colors the full-screen `#nexus-veil` div to the portal's color.
3. Non-reduced-motion: animates the camera from its current position to just in front of the portal's face (`portal.position + normal * 0.45`, where `normal` is the group's local +Z rotated by its `rotationY`) over `ENTER_DURATION` (1.05s), easing with `easeInOutCubic`. The veil's opacity ramps in during the back half of that animation (`t > 0.55`). `navigate()` fires `ENTER_DURATION * 1000 + 60` ms later.
4. Reduced-motion: skips the camera flight — just fades the veil to full opacity over 0.25s and navigates after 280ms.

`navigate()` is a plain `window.location.href = /?v=<name>` — the same query param the [[Cloudflare Worker]] and `scripts/dev-proxy.mjs` already understand for manual version overrides.

## Labels

The three visible portal labels in `#nexus-labels` are real anchor tags (`href="/?v=<name>"`), not canvas-drawn text — good for SEO, keyboard access, and screen readers. Each frame, `nexus.ts` projects the portal's 3D position (offset down by `labelOffset`, which accounts for the current `layoutScale`) through the camera into normalized device coordinates, then converts to a CSS `translate()` on the label element. This keeps the HTML labels pinned under their portals as the camera parallaxes, without any DOM-based 3D layout library.

Hover and keyboard focus are unified: hovering a portal's disc (raycast) or focusing/hovering its label both set the same "highlighted" state, which drives `uHover` on the shader and the label's `:hover`/`:focus-visible` color transition to `--portal-color`.

## Fallback and Accessibility

- **No WebGL:** `webglAvailable()` checks for a `webgl2`/`webgl` context before doing anything else. If it fails, `showFallback()` hides the scene and floating labels and reveals `#nexus-fallback` — a plain list of the same three links with static colored glyphs, no JS scene required beyond the check itself.
- **`<noscript>`:** a third, always-present plain-link list for JS-disabled clients.
- **`prefers-reduced-motion: reduce`:** portals render at full scale immediately (no bloom-in), no bobbing, no parallax drift, no camera fly-through on enter (see Enter Sequence above), and the CSS intro fades (`.nexus-fade`, `.portal-label`) are skipped via a media query in `index.astro`'s `<style>` block.
- **Portrait label sizing:** a `max-width: 640px` media query shrinks label/blurb/branch font sizes so three stacked labels plus their branch names don't crowd a narrow viewport.

## Bundle Size

The scene's client JS bundle is **~131 KB gzipped** (three.js + the scene code), well under the plan's <1 MB target for this feature, and it's the only JS the `index.astro` page loads (no `ClientRouter`/view-transitions script, since this page doesn't use Astro's `<ViewTransitions />`).

## Local Development

Like the other version branches, this one needs its own `npm install` (dependencies aren't shared across git worktrees) and Node ≥ 22:

```bash
cd ../wt/nexus   # or wherever you've checked it out
npm install
npm run dev      # localhost:4321
npm run check    # astro check
```

See [[Development]] for the general multi-worktree setup. Unlike the "Adding a New Version" steps in [[Branching Strategy]], this branch is intentionally **not** added to the `VERSIONS` array or given a `VersionSwitcher` entry — see the routing decision above.

## Remaining Setup

The **switcher button is done** (the NEXUS launcher, shipped to `content` and all three version branches). Two infrastructure steps remain before clicking it actually lands on the nexus:

1. **Create the Cloudflare Pages project.** This step needs the Cloudflare dashboard (Pages → Create Project → Connect to Git → select `sean-m-higgins/seanmh.com`, production branch `version/nexus`, build command `npm run build`, output directory `dist`) — the GitHub App connection can't be done from the CLI/wrangler. See [[Cloudflare Pages]].
2. **Teach the Worker to resolve `/?v=nexus`.** `worker.js` must recognize `nexus` as a valid `?v=` override target and proxy it to the new `seanmh-nexus.pages.dev` origin — **without** adding it to the `VERSIONS` rotation weights (so it never gets randomly assigned). Until then, `/?v=nexus` falls through to a normal random/cookie version, so the launcher button is a no-op in production.
