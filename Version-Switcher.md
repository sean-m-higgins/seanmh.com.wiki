# Version Switcher

## Casa Higgins discovery

Casa Higgins (`h-gaudi`) is deliberately **not** a switcher choice. The synchronized dial continues to offer Scroll, Card, and Terminal only. H's copy of `VersionSwitcher.astro` remains byte-identical as part of the shared-file contract, but its layout does not render that component. Visitors discover H through [[Nexus]], and H provides an explicit upper-right Nexus return button. See [[Gaudi]].

Each version branch includes a shared `VersionSwitcher.astro` component that lets visitors manually switch between portfolio versions. The current implementation is the Phase 1 **universe dial** with cross-document View Transition plumbing.

## UI

The switcher is a floating dial in the bottom-left corner:

- A compact circular core shows the current version glyph.
- Hover/focus expands the dial to reveal **Scroll**, **Card**, **Terminal**, and **Game** options.
- Tapping the core toggles the dial open on touch devices.
- The current version is highlighted with the accent color.
- The dial uses a glass-blur backdrop and supports dark mode.

### Findability

Because the dial sits quietly in the corner, a few cues help visitors notice it's interactive:

- **Livelier glow** — the `dial-glow` pulse keeps a faint base glow and pulses brighter, so the control never fully recedes.
- **Shine sweep** — a `.dial-shine` gloss periodically sweeps across the core (clipped to its circle). It's white in dark theme; on the light theme the core is white, so the gleam is accent-tinted instead (`html:not(.dark) .dial-shine`) to stay visible.
- **Attention nudge** — if the visitor hasn't hovered/focused/clicked the switcher (or the Nexus portal) within **7 seconds**, the script adds a `.nudge` class: radar-ping rings (`.dial-ping::before/::after`, a sibling kept outside the dial's `overflow-hidden` so they aren't clipped) expand out from behind the dial a few times, with a gentle press-me pulse on the core (`dial-nudge`). The first interaction cancels it, and it fires at most once per page load.
- `prefers-reduced-motion: reduce` disables the shine, ping, and pulse.

Current glyphs:

| Version | Label | Glyph |
|---|---|---|
| `a-scroll` | Scroll | `∿` |
| `b-card` | Card | `▣` |
| `c-terminal` | Terminal | `❯` |
| `d-3d-game` | Game | `△` |

The open dial's `max-width` is `24rem` to fit the fourth pill (it was `18rem` for three).

The **Game** entry is the one dial option the Worker will never serve by default, but it's an explicit visitor choice, so it belongs in the dial the way the other versions do. It's also the [[Halfpipe Game]]'s only in-page entry point. Note the game's own page does **not** render the dial — like [[Nexus]], it has its own corner links out — so the pill is a one-way trip in, exactly like the Nexus portal.

### Nexus launcher

Above the dial floats a separate **Nexus portal** — the manual entry point into the [[Nexus]] (the 3D portal world). Rather than a labelled button, it looks like what it leads to: a small portal. It's **revealed on hover**, not on page load: while the dial (or the portal itself) is hovered, focused, or tapped open, a liquid effect plays — a droplet pulls vertically up off the dial core (an SVG "goo" filter, `#nexus-goo`, merges a base puddle and a rising teardrop with a stretching neck that pinches off), which then blooms open into the portal: a glowing rim over swirling energy (a rotating conic-gradient cycling the three portal colors — scroll indigo, card orange, terminal green) with a bright convergent center for tunnel depth, bobbing gently. Leaving the dial fades it back out.

Key implementation details, all in `VersionSwitcher.astro`:

- The launcher is a real `<a href="/?v=nexus">` link, deliberately rendered **outside** the dial's `overflow-hidden` nav so the droplet can escape upward. It carries `aria-label` (accessible name) and `title` (hover tooltip) since it has no visible text.
- **Trigger:** the inline script toggles a `.nexus-active` class on the launcher on `mouseenter`/`focusin` of the dial or the launcher (and on touch `.open`), and removes it on leave after a **220ms grace period** — that grace bridges the small gap between the dial and the floating portal so travelling up to click it doesn't drop and restart the animation. All entrance/swirl/bob animations live under `.nexus-active`; the base state is fully dormant. The portal fades back out via a CSS transition when the class is removed.
- The goo layer (`.nexus-goo` + two `.nexus-blob`s) only performs the liquid pull-away, then fades out; `.nexus-portal` (a `-swirl` conic layer + a `-core` radial-depth layer) blooms in as the button. It's round and centered over the core, so it clears the viewport edge without the offset the old pill needed.
- `pointer-events` are scoped so only the portal is interactive — the dial underneath stays fully clickable.
- **Entry hint:** a `.nexus-hint` label inside the launcher, "Click to enter the Nexus ↗", appears up and to the right of the portal while `.nexus-active` is set, so the portal reads as clickable. It keeps the portal's own violet palette on every version, including the ported copies.
- `prefers-reduced-motion: reduce` skips the liquid and the swirl/bob and just presents the (static) portal above the dial while active. Keyboard focus shows a ring on the portal.

Unlike the dial options, Nexus is **not** a `versions`-array entry and **not** in the Worker's `VERSIONS` — it's a one-way manual link. See [[Nexus]] for why. (The Game pill *is* a `versions` entry but is likewise never served by default — see the glyph table above.)

## Location Per Branch

| Branch | Layout File | Component |
|--------|------------|-----------|
| `version/a-scroll` | `src/layouts/BaseLayout.astro` | `src/components/VersionSwitcher.astro` |
| `version/b-card` | `src/layouts/CardLayout.astro` | `src/components/VersionSwitcher.astro` |
| `version/c-terminal` | `src/layouts/TerminalLayout.astro` | `src/components/VersionSwitcher.astro` |
| `version/f-blueprint` | `src/layouts/BaseLayout.astro` | ported copy — see [[Blueprint]] |
| `version/g-travel` | `src/layouts/BaseLayout.astro` | ported copy — see [[Travel]] |

The component stays byte-identical across the six branches `scripts/check-shared.mjs` covers — the three portfolio versions plus both games and Casa Higgins, which keep the file in their tree without ever rendering it. The layout passes the current version as a prop:

```astro
<VersionSwitcher current="c-terminal" />
```

### The two path apps carry ported copies

[[Blueprint]] and [[Travel]] both render the dial, but neither uses Tailwind, which the shared kit's markup is written in. Each carries its own copy where those utility classes are replaced by rules in the component's style block and the palette comes from that version's tokens — mint on Blueprint, amber on Travel. The markup structure and the script are untouched, so a fix here still ports across by hand, but `check-shared.mjs` does **not** cover those two branches and byte-identity is not claimed for them.

Neither appears as a pill. They are path namespaces, not selectable versions, so their dial offers Scroll, Card and Terminal while the core glyph shows where the visitor is standing (`⊞` for Blueprint, `⊕` for Travel).

[[Films]], the third path app, does not render the dial at all; its masthead links back to the portfolio instead. The shared component sits in its tree unused, outside `check-shared.mjs`.

## How Switching Works

1. Clicking a non-current version navigates to `/?v=<name>` (e.g. `/?v=b-card`).
2. The link has `data-astro-reload` to force a full document navigation. That is required because each version is a separate deployed site behind the Worker.
3. The Cloudflare Worker intercepts the request, strips the Worker-only `v` param before proxying, and proxies to the requested origin.
4. Worker sets a new `pv` cookie so subsequent requests stay on that version.
5. The destination page can run a cross-document View Transition because all versions are served from the same public origin (`seanmh.com`).

To exercise this flow locally (all versions on one origin), use the dev proxy — see [Development → Testing Version Switching Locally](Development#testing-version-switching-locally).

## Cross-Document View Transitions

Two shared files make the cinematic switch work:

| File | Role |
|---|---|
| `src/components/VersionSwitcher.astro` | Dial UI plus `pageswap` / `pagereveal` handlers that remember the previous version and add transition types. |
| `src/styles/transitions.css` | `@view-transition { navigation: auto; }`, named transition groups, per-version animation flavors, and reduced-motion handling. |

### Named shared elements

- `.universe-dial` has `view-transition-name: universe-dial` so the dial morphs across documents.
- Each version has exactly one identity headline tagged `.vt-sean-name`, which maps to `view-transition-name: sean-name`.
- Version intro containers use `.vt-skip-intro` so arrivals from a switch do not replay the page's full intro animation while the transition is already doing the reveal.

### Transition types

The dial script stores the departing version in `sessionStorage` during `pageswap`. On `pagereveal`, it adds types such as:

- `from-a-scroll`
- `from-b-card`
- `from-c-terminal`
- `to-a-scroll`
- `to-b-card`
- `to-c-terminal`

`transitions.css` uses these to style per-version flavor: terminal CRT in/out, card tilt, scroll rise, plus a base root cross-fade.

## Progressive Enhancement

Browsers without cross-document View Transitions ignore the CSS and navigate normally. `prefers-reduced-motion: reduce` disables transition animations. The switcher must never block navigation on View Transition support.

## Meta Tag

Each version's layout includes a meta tag identifying the version:

```html
<meta name="portfolio-version" content="a-scroll" />
```

The dial script reads this to know the current page when storing transition state.

## Modifying the Switcher

Treat the switcher kit as shared infrastructure:

1. Update `src/components/VersionSwitcher.astro` and/or `src/styles/transitions.css` on the `content` branch when possible.
2. Cherry-pick that one commit to `version/a-scroll`, `version/b-card`, `version/c-terminal`, `version/d-3d-game`, `version/e-2d-game`, and `version/h-gaudi`. `version/nexus` is a judgement call: it keeps the files but never imports them and its switcher copy has already diverged, so pick onto it only when the change is worth the merge (the `△` commit applied cleanly and was taken).
3. Run `node scripts/check-shared.mjs` from the `main` checkout — it enforces byte-identity across the six branches in step 2 and requires a worktree per branch.
4. **Port the change by hand to `version/f-blueprint` and `version/g-travel`.** Their copies are outside the check, so nothing flags a missed port: the Nexus entry hint reached every covered branch on November 16, 2026 but not these two until November 24.
5. Build each branch you touched; the switcher is shared, so a break is a break everywhere.
6. If adding a new version, update the Worker's `ROUTABLE`/`VERSIONS` arrays, `scripts/dev-proxy.mjs`, the dial's `versions` array *and* its `Props` union, the open dial's `max-width` if the pill count grew, and a `to-<name>` transition flavour in `transitions.css`.
