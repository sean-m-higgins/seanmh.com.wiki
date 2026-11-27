# Nexus

`version/nexus` is the portfolio's opt-in 3D entry world. Each destination appears as a glass orb containing a miniature animated representation of its experience. The portals replace the normal universe dial; labels remain real HTML links, and activating either an orb or its label flies through the glass before navigating.

Nexus auto-deploys to `seanmh-nexus.pages.dev` and is reached through `/?v=nexus`. It is in the Worker's manual-only `ROUTABLE` collection but never in the default `VERSIONS` collection.

> **Documentation verification — September 21, 2026:** compared with the current `version/nexus` working tree. This page includes the completed glass-orb redesign, orbital carousel and ambient field, Blueprint, Travel, and the Casa Higgins portal. The Films orb and moons were added November 17, 2026. Remaining hardening work is tracked in `plans/plan.html` rather than another Nexus plan.

## Destinations

The typed `src/content/versions.ts` catalog drives the page labels, accessible fallbacks, layout, and scene builders:

| Destination | Miniature world | Public route |
|---|---|---|
| Scroll | flowing aurora ribbons | `/?v=a-scroll` |
| Card | drifting card constellation | `/?v=b-card` |
| Terminal | falling glyph rain | `/?v=c-terminal` |
| Halfpipe | wireframe pipe and rider | `/?v=d-3d-game` |
| Counter | miniature boxing exchange | `/?v=e-2d-game` |
| Blueprint | animated systems drawing | `/systems/` |
| Travel | miniature globe and North Atlantic route | `/travel/` |
| Casa Higgins | catenary arches, branching columns, and ceramic color | `/?v=h-gaudi` |
| Films | square paper frames drifting forward, each drawing a film's subject in a boiling pencil line | `/films/` |

The `href` field is explicit because Blueprint and Travel are path-owned content while Casa Higgins uses a version preference. Casa Higgins is intentionally absent from the shared portfolio switcher: Nexus is its discovery surface, and its own masthead has a direct return control. Adding another destination requires one catalog entry and one interior builder.

### Films moons

Films is the one destination with children. Beneath its orb, one small glass moon per film (`grain`, `gesso`, `ramp`, `sunny`, `purr`) links to `/films/<slug>/`, with real links under the label for keyboard and touch, and nested links in both fallbacks. The optional `children` field is a static copy of the films catalog on `version/i-films`, so it must be updated whenever a film ships there. Add a moon only after its film page is live, or it links to a 404. All five moons link to live film pages as of November 27, 2026. See [[Films]].

## Scene architecture

Each orb contains a back glass shell, a lightweight animated interior, and a front fresnel shell that doubles as the raycast target. Fixed render order and disabled depth writes keep the transparent layers stable without postprocessing or transmission passes. A surrounding 1,400-point starfield provides depth.

The destinations now occupy a horizontal orbital carousel rather than the redesign's original static arc/grid. Ring radius is derived from destination count so adjacent orbs retain a minimum chord distance; scale steps down only after six destinations. One orb snaps into the front, actionable slot while the others recede around the ring. The scene also contains four quiet low-poly artifacts—a telescope, courier craft, visitor saucer, and signal buoy—positioned in depth so pointer/tilt parallax makes the space feel inhabited without competing with the destinations.

## Interaction

- Dragging, horizontal/vertical wheel input, the previous/next buttons, and the left/right arrow keys rotate the orbit. Momentum settles through friction and a spring snap.
- Only the settled front orb is actionable. Its real HTML label is the sole label in the tab order; an ARIA live status announces the active destination and position.
- Pointer movement and calibrated phone tilt provide restrained camera parallax. Hovering the orbit controls suppresses that drift so the translucent buttons remain visually steady.
- Hover or label focus brightens the active orb and accelerates its miniature clock.
- A tap that did not become a drag raycasts the active shell directly.
- Entry widens the glass glow, expands the miniature, flies the camera into the orb, then completes under a colored veil.
- Reduced motion removes momentum and ambient movement, snaps between destinations, and substitutes a short veil fade for the camera flight.

## Fallbacks

Labels are real anchors reprojected under their orbs on every frame. If the WebGL capability check fails, the page reveals a styled list of the same destinations. A separate `<noscript>` list preserves navigation with JavaScript disabled. Keyboard focus, drag/touch controls, reduced motion, and iOS orientation permission are supported.

Renderer-construction failure after a successful capability probe and runtime `webglcontextlost` recovery remain open hardening items in the canonical project plan.

## Local development

Use Node 22.12 or newer, then run `npm run check` and `npm run build`. For same-origin navigation with all destinations, preview Nexus on port 4325, Blueprint on 4327, Travel on 4328, Casa Higgins on 4329, Films on 4330, and run `scripts/dev-proxy.mjs` from the main worktree.
