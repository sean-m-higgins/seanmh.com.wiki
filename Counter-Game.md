# Counter Game (e-2d-game)

`version/e-2d-game` is the sixth standalone version and the second that isn't a portfolio: **COUNTER**, a 2D boxing score-attack game. Read the opponent's telegraph, slip or duck, then fire back inside the opening the dodge buys you. Clean counters build a chain multiplier *and* the opponent's heat, so the game speeds up exactly as fast as you get good at it. The only portfolio content on the page is a corner link back to [[Nexus]] and the [[Halfpipe Game]].

Where the halfpipe is three.js, this one is deliberately **plain Canvas 2D with DOM overlays** — no three.js, no bitmap assets, no models. It is the companion piece the `d-3d-` prefix was reserving room for. The temporary build spec has been retired; this page is the durable implementation record and unfinished follow-ups live in `plans/plan.html` on `main`.

> **Documentation verification — August 27, 2026:** compared with the clean `version/e-2d-game` branch tip (`adc527f`) and the main Worker routes/tests. The game design, implementation, tuning, deployment posture, and known gaps from the retired build spec are represented here.
>
> **Deployment status: live.** Verified end-to-end on production: `seanmh.com/?v=e-2d-game` returns `200` with `X-Portfolio-Version: e-2d-game`, the sticky `pv` cookie carries the version on a subsequent cookieless-URL visit, document responses come back `private, no-store`, and `e-2d-game` is never served by default (cookieless hits go to `a-scroll`).
> - The **`seanmh-2d-game`** Pages project is git-connected to `version/e-2d-game` and serving [seanmh-2d-game.pages.dev](https://seanmh-2d-game.pages.dev); auto-deploys on push.
> - `GET /api/score/boxing` answers `{"top":[]}` from the deployed Worker, isolated from the halfpipe's `/api/score`.
> - The deployed `_astro` bundles are byte-identical to a local build of the branch tip, and the shipped game chunk carries the warmup tuning, the safe-area probe, and the cached halftone.
>
> **Routing decision:** same posture as [[Nexus]] and the [[Halfpipe Game]]. `e-2d-game` is in `ROUTABLE` but **not** in `VERSIONS`, so it can never be the `DEFAULT_VERSION` handed to a visitor who did not ask for it. See [[Cloudflare Worker]].

## The Game

**Loop:** title → drop in → read punches until the pressure meter empties → score, personal best, delta, counters/hits/best-chain → `R` (or tap anywhere) to restart. No menu between the final bell and the next bout.

**Controls:** `←`/`A` slip left, `→`/`D` slip right, `↓`/`S` duck, `Space`/`J` counter, `R` restart, `M` sound. On touch, four persistent ringside buttons in the same order.

**The exchange:** the opponent telegraphs one of three punches — left straight (slip right), right straight (slip left), or hook (duck). Defending correctly inside the defense window opens a short counter window; pressing counter inside that window scores. Defending without countering avoids damage but scores nothing, which is the rule that stops turtling.

**Failure:** the **pressure meter is the run clock**. It drains continuously, refills on counters, drops hard on a hit, and ends the bout at zero. Passive play loses slowly by design.

**Scoring:**

```
counter = 100 × timing (1.5× perfect, else 1×) × chain     (chain +0.2 per counter, capped 4×)
```

Chain resets on a hit, a wrong guess, or a counter whiff.

**Escalation** is a single `heat` value: every clean counter raises it, every hit lowers it. Heat shortens telegraphs, narrows both windows, and starts scheduling two- and three-punch flurries. Taking a hit drops heat and buys a longer recovery beat, so the game self-corrects instead of spiralling.

## Difficulty and the Opening Warmup

The first playable pass was **too hard**, and simulation showed the reason was counter-intuitive: the dominant killer was reacting *too fast*, not too slow. The defense window originally covered only the last 0.48s of a 0.88s telegraph, so a correct read at 0.3s registered as an early press and cost a full third of the pressure bar. Early hits outnumbered late hits roughly 115-to-4 for an average player.

Every bout now opens with a **30-second warmup**, decaying on an eased (`x²`) curve to full difficulty:

- the defense window covers nearly the whole telegraph, so a fast correct read is never punished
- the counter opening is widened
- heat accumulates at a fraction of its normal rate

Measured against a reaction-time player model, sub-15-second washouts fell from **68% → 18%** for an average player and **27% → 2%** for a quick one, while expert runs stayed at ~83s.

The warmup is a pure function of elapsed bout time, so **every player gets the identical ramp** and global scores stay directly comparable. There is deliberately no difficulty setting.

A second tuning pass fixed the opposite problem: the late-bout drain ramp used to plateau below the maximum rate a flawless player could earn pressure, so a good player's bout **never ended**. The ramp now provably outruns even perfect flurry countering, so every bout terminates well inside the leaderboard's 300s plausibility ceiling. `test/combat.test.mjs` guards this with a flawless-run regression test.

## Files

| File | Role |
|---|---|
| `src/pages/index.astro` | Shell: canvas + HUD + screens |
| `src/layouts/GameLayout.astro` | Fullscreen dark layout; no dial, no nav/footer |
| `src/components/GameCanvas.astro` | Canvas, fallback card, and the bootstrap that lazy-loads the game chunk behind the start button |
| `src/components/StartScreen.astro`, `Hud.astro`, `GameOver.astro` | DOM screens/HUD |
| `src/scripts/game/combat.ts` | **Pure** state machine: phases, defense/counter resolution, scoring, heat, warmup. No DOM. |
| `src/scripts/game/tuning.ts` | **Every feel-critical number in one file** |
| `src/scripts/game/scene.ts` | Canvas 2D renderer: ring, fighters, cue badge, particles, responsive layout |
| `src/scripts/game/main.ts` | Fixed-step loop, event dispatch, restart, visibility pause |
| `src/scripts/game/input.ts`, `hud.ts`, `storage.ts`, `rng.ts`, `audio.ts` | Keyboard+touch, DOM binding, localStorage bests, seeded PRNG, Web Audio |
| `src/scripts/game/leaderboard.ts` | `/api/score/boxing` client + game-over panel |
| `test/combat.test.mjs`, `test/storage.test.mjs` | 14 tests over the pure modules (`npm test`) |

Because `combat.ts` is pure and DOM-free, the whole scoring and pacing model is unit-testable and can be driven headlessly — which is how the difficulty above was measured. In dev builds `window.__counter` exposes `state()` and `dropIn()`.

## Look

Screen-printed fight poster: `#17130f` ink-black, `#f2e8d5` canvas cream, and a red accent `#d33e2d` that replaces the site's indigo on this branch. Ink-black silhouettes, halftone dot texture, animated ropes, impact particles.

The title screen originally sat under a full-viewport rotating sunburst, which was **removed for being dizzying** — a large rotating radial pattern is a vestibular trigger. It's now static ring lights plus a masked halftone, where the only motion is a slow opacity breath (brightness with no direction for the eye to track). `prefers-reduced-motion` drops even that, along with screen shake and particles.

## Mobile

The game is built for portrait and landscape phones, with several specifics worth knowing:

- **Safe areas matter here.** `GameLayout` sets `viewport-fit=cover`, so every HUD corner, the control row, and both overlay screens position against `env(safe-area-inset-*)`. Without that the score and pressure bar render *underneath* the Dynamic Island.
- **The canvas reserves the control band.** Where touch controls are on screen, `computeLayout()` in `scene.ts` fits the world into the band between the HUD and the buttons rather than centring it in the viewport — otherwise the button row lands exactly on the fighters' legs in landscape. Desktop framing takes a separate, unchanged code path.
- `HUD_TOP_BLOCK` in `scene.ts` mirrors the HUD's height as a constant. **If `Hud.astro`'s top block changes size, that number must change with it.**
- The halftone backdrop is stamped into an offscreen canvas once per resize. Drawn per-frame it cost ~790 arc fills per frame (~47,000/sec).

## Leaderboard

Local-first, same posture as the halfpipe: `localStorage` under `seanmh:e-2d-game:counter:v1` holds personal best, daily best, and recent runs; storage failures never block play.

Global: a top 10 backed by **`/api/score/boxing`** — a separate endpoint, a separate `bx:top` KV key, and a separate rate-limit namespace from the halfpipe's `/api/score`, so neither game can write onto the other's board or exhaust its limit. The panel hides itself when the endpoint doesn't answer, so `.pages.dev` direct access and local dev stay fully playable. See [[Cloudflare Worker]] → `/api/score/boxing`.

## Performance

**~1 KB gz** shell script (the game is dynamically imported behind the start button) and **~7.7 KB gz** for the game chunk itself — two orders of magnitude under the halfpipe's ~137 KB, because there is no 3D library. No runtime dependencies beyond Astro and Tailwind. DPR capped at 2, rAF paused on `document.hidden`, fixed 120 Hz simulation step decoupled from render.

## Local Development

```bash
cd ../wt/e-game
npm install       # Node ≥ 22.12
npm run dev       # localhost:4321
npm test          # 14 tests over the pure combat/storage modules
npm run check     # astro check — the type gate
```

For the [[Version Switcher]]/proxy flow the dev proxy maps `e-2d-game` to port 4326 (`npm run preview -- --port 4326`). See [[Development]].

Feel-tuning lives entirely in `src/scripts/game/tuning.ts`; the warmup and drain-ramp constants there are the ones worth touching first.

## Known Gaps

- **No real-device playtest yet.** Everything above was verified through unit tests, headless simulation of the combat model, and computed layout mockups — not by playing it on hardware. Rendering, touch feel, audio, and frame rate on a real phone are unverified. The `.pages.dev` URL bypasses the Worker and is the easiest way to test.
- **No dial by design.** The branch remains inside the shared content contract and enforced by `check-shared.mjs`, but `GameLayout` does not render the portfolio dial. The games were removed from the shared dial in the current branch tips; Nexus is the intended discovery hub. `transitions.css` is still imported, so its game transition rules ship but remain inert on this standalone layout.
- **Discovery can still be reviewed.** Counter is linked from Nexus and reciprocally from Halfpipe. If another in-product entry is desired, decide it as a navigation/product change without putting a game back into the résumé-version rotation.
