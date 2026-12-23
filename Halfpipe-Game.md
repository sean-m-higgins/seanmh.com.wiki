# Halfpipe Game (d-3d-game)

[`version/d-3d-game`](https://seanmh.com/?v=d-3d-game) is an opt-in arcade snowboard game. Pump the transitions to build speed, launch off the lip, spin and grab in the air, and land clean to build a multiplier before the clock runs out.

Like [[Nexus]] and [[Card Background]] it's built on [three.js](https://threejs.org), but here the canvas is a full game simulation, not a scene or a background. The original build spec (concept selection, rejected alternatives, phases) lives on the branch as `version-d-3d-game.html`; where it and this page differ, this page is current.

> **Deployment status: live.** The rebuilt game (new world, rider, sound, replays, and tests; same physics and scoring) shipped December 22, 2026 as `8f17ab1` and `ae1bc49`. Verified end-to-end on production: `seanmh.com/?v=d-3d-game` proxies to the game (`X-Portfolio-Version: d-3d-game`), the sticky cookie works, the game is never served by default, and `GET /api/score` answers from the deployed Worker.
> - The **`seanmh-3d-game`** Pages project is git-connected to `version/d-3d-game` and serving [seanmh-3d-game.pages.dev](https://seanmh-3d-game.pages.dev) (created via the Cloudflare API, mirroring the other projects' config; auto-deploys on push).
> - The [[Version Switcher]] now carries a **`△` Game** pill on every portfolio version, so the game has a real in-page entry point, and arriving at it plays the `vt-game-in` transition. Fully wired.
>
> **Routing decision:** same posture as the Nexus. `d-3d-game` is in `ROUTABLE` but **not** in `VERSIONS`, so it can never be the `DEFAULT_VERSION` served to a visitor who did not ask for it — a game is a bad thing to hand a recruiter unannounced. See [[Cloudflare Worker]].

The `d-3d-` prefix is deliberate: it left room for a 2D game version, which now exists — see [[Counter Game]] (`version/e-2d-game`, dev-proxy port 4326).

## The Game

[The December 23, 2026 update](https://github.com/sean-m-higgins/seanmh.com/commit/7d2558a) adds ghost challenges, full-run replay and practice. Ranked physics, scoring, the clock and existing saved recordings are unchanged.

**Drop in** starts a timed run. Press `R` to restart in the current mode. The pause menu lets you switch modes, which starts a fresh run.

**Practice** gives you unlimited attempts. After each landing, the HUD shows your rotation error, whether you released your grab in time, and one tip for the next wall. Practice skips recording, personal bests, saved ghosts, run history, lesson progress and leaderboard requests. Pause and choose **Start a timed run** to compete again.

### After a timed run

- **Challenge a friend** shares a ghost through the system share sheet, clipboard or a selectable link. The URL fragment contains a version, input changes, step count and score. No initials or server storage are needed. Runs up to ten minutes can be shared.
- Open a challenge to see the target. The game replays the inputs to verify the score and duration. An incompatible or incomplete link still lets you play. The invited ghost rides in place of your own until you leave the challenge. Opening a link never overwrites your saved ghost. Your own timed run can still earn a new personal best.
- **View run** opens the full replay, even for a zero score. Scrub the timeline, play or pause, and select Chase, Side, Lip or Long lens. With reduced motion, press Play to begin. Use **Results** or Escape to return.
- In browsers that support recording, move the playhead to each boundary and choose **Set start** and **Set end**. Select **Save clip** to record that range at normal speed from the selected camera. Keep the tab visible until recording finishes. The separate **Save clip** button on the results screen still records the best trick in slow motion.

### Riding and scoring

**Controls:** `←`/`→` (or `A`/`D`) steer on the snow and spin in the air. `Space` pumps through the transitions and grabs in the air — same key, different context — and you must **release it before landing** to land clean. On touch: drag to steer/spin, hold the on-screen Pump button. On a gamepad: stick or d-pad to steer/spin, `A` or the right trigger to pump/grab. `P` or `Esc` (Start on a gamepad) pauses, `M` mutes.

**Failure:** the run clock starts at 40s and only clean landings extend it (+2.2s, capped at 60s). Cautious straight airs score almost nothing, so playing safe loses slowly — the design's core rule.

**The compounding loop** (the reason this concept won in the plan): every clean landing banks a small speed boost, more speed means more air, more air means more rotation *and* a tighter landing window. The game escalates exactly as fast as the player improves — no difficulty variable anywhere. Bails self-correct: you lose speed, which lowers the next air, which widens the window and lets you recover.

**Scoring:**

```
trick = (rotation° × grab_bonus + 60) × air_time
run   = Σ tricks × landing_chain     (chain +1 per clean landing, resets on bail)
```

Rotation scores continuously (a 630 beats a 540 with no authored trick list). Tricks are named after the fact for display only (`sim/tricks.ts`: frontside, backside, alley-oop, and Indy, Mute, Melon or Method); a name never changes the points. Landings resolve as **clean** (within 32° of a flat board), **sketchy** (within 65°, 0.4× points, chain preserved but not grown), or **bail** — over-rotation, holding the grab into the snow, or hucking to flat.

## Physics Model

All gameplay lives in the pipe's 2D cross-section (the pipe is uniform along z; down-pipe motion is purely decorative). The surface is parametrized by signed arc-length `s` from the pipe center: flat bottom → circular transition (radius 5) → short vert → lip at ±(`S_LIP`). On the surface the sim integrates gravity along the slope, drag, pump acceleration (only effective in the curved transition, capped at speed 30), and steering. Passing the lip while moving outward launches the rider into ballistic air with a slight inward drift so they land back on the wall; landing projects air velocity onto the surface tangent, so landing high on the wall keeps speed and landing low bleeds it — the risk/reward is physical, not scripted.

Simulation runs at a fixed 120 Hz step decoupled from render, is fully deterministic (no physics engine, no randomness — the seeded PRNG only drives cosmetic decor, re-seeded daily), and pauses when the tab is hidden.

**Physics, scoring, and the clock are frozen.** Replays, the ghost, and every score on the leaderboard depend on them. A run is stored as its inputs alone and plays back exactly; `test/golden.test.ts` fails if a run changes by a single bit.

## Files

All under `src/scripts/game/` unless noted.

| Path | Role |
|---|---|
| `sim/` | The game itself: pure, deterministic, no DOM. Pipe math, surface and air physics, scoring, clock, trick names, recordings, and the autopilot. `tuning.ts` holds every feel-critical number |
| `render/` | Draws it. `stage.ts` owns the renderer and frame order; each piece of the world is a part (`part.ts`) that reads the same frame and events. `world/` is sky, snow, venue, and effects; `rider/` is the rider; `quality.ts` picks and adjusts the quality level |
| `audio/` | Music, crowd, and board sounds, all synthesised |
| `ui/` | The DOM: HUD, results, input, practice tips, storage, leaderboard, ghost links, replay controls and video capture |
| `playback.ts` | Drives the best-trick loop, full-run viewer, seeking and clip boundaries in simulation steps |
| `main.ts` | Joins them: loop, screens, ghost, replay |
| `src/components/` | `StartScreen`, `Hud`, `PauseScreen`, `GameOver`, `Challenge`, `Cinema`, `Wordmark`, `Backdrop`, and `GameCanvas` (canvas, fallback card, lazy load) |
| `src/layouts/GameLayout.astro` | Fullscreen dark layout, no nav or footer |

`/#lab` freezes the game and exposes `window.__lab` to put it in an exact state, for the browser tests and screenshots. `/#lab&webgl&quality=low` also forces the WebGL2 path and a quality level.

## Getting In and Out

The game sits in the [[Version Switcher]] dial as **`△` Game** on `a-scroll`, `b-card`, and `c-terminal` — a normal `/?v=d-3d-game` link, so the Worker pins the sticky `pv` cookie exactly as it would for any version switch. Arriving plays `vt-game-in` from `transitions.css`: the new page drops in from above under a flash of floodlight (brightness/saturation ramp), the game's counterpart to the terminal's CRT power-on.

The full-screen game omits the switcher dial. The title, pause, results, and graphics fallback screens all link to the résumé, [[Counter Game]], and [[Nexus]]. Press Escape during a run to reach those links.

Because the switcher kit is shared, the `△` change was made once on `content` and cherry-picked to `a-scroll`, `b-card`, `c-terminal`, `d-3d-game`, and `nexus` — see [[Version Switcher]] → Modifying the Switcher, and note `scripts/check-shared.mjs` now enforces the contract on `version/d-3d-game` too.

## Look

A night superpipe under floodlights: `#0b0d1a` sky, cool snow, and the accent indigo `#6366f1`, with aurora teal `#86f0cb` for being ahead of your best and lamp orange `#ffc49b` for trouble. Type is Archivo, one variable family where width is the volume, self-hosted by Astro's font support.

**The mountain wakes up as the chain grows.** One number, `heat` (0 to 1, from the landing chain), drives the aurora, crowd, floodlights, snow sheen, and music together. A bail drops all of it.

- **World:** carved snow with the rider's tracks, forest, mountains, light towers, a crowd, and a big screen. Everything is built in code; there are no models or image files.
- **Rider:** jointed and posed by the physics, with springs and a scarf. Its mesh is built in a worker.
- **Camera:** sits closer at the top of an air and always has the landing wall in frame on the way down.
- **Results:** the best trick replays in slow motion beside the score and can be saved as a video (MP4 where the browser can write it, otherwise WebM).
- **Ghost:** the best run rides along on the next one.

Motion uses `cubic-bezier(0.16, 1, 0.3, 1)` at 160, 420, and 900 ms (`src/styles/global.css`).

## Leaderboard

Local-first: `localStorage` holds the personal best, today's best, and recent runs; the HUD shows a live progress bar toward the personal best and the game-over screen shows the delta ("403 short of your best").

Global: the game-over screen shows a **global top 10** backed by `POST/GET /api/score` on the router Worker (Workers KV, one small JSON list). If the score makes the cut, a 3-character initials form appears; initials are remembered. Where the endpoint is out of reach the panel says so and the game carries on.

Anti-forgery is proportionate (validation, per-IP rate limit, a plausibility ceiling derived from the game's own scoring math) — see [[Cloudflare Worker]] → `/api/score`. `serverAccepts()` in `ui/leaderboard.ts` mirrors the Worker's rule so nobody is asked for initials the server will refuse; change the two together.

**Known limit:** the Worker's ceiling is stricter than the game. Honest runs that score over 5,000,000 or land more than once every 3 seconds are not offered a place.

## Fallbacks and Accessibility

- **WebGPU, then WebGL2.** With neither, a card with links to the other versions — never a blank canvas.
- **No JavaScript:** the title, the reason the game can't run, and the links out are on screen.
- **Storage blocked:** the game plays, and bests last as long as the page does. Saved data is checked field by field, so one bad value never costs a player their best.
- **Reduced motion:** no camera shake, field-of-view push, or snowfall; the title holds still, and results show a still of the best trick instead of the replay.
- **Input.** Keyboard and touch still work if gamepad access is unavailable or denied. Losing window focus clears keyboard and touch input. Losing pointer capture releases the corresponding touch control. Hiding the tab pauses a live run until the player resumes. Typing initials never steers the rider.
- **Audio.** A run can start without Web Audio. If only audio capture is unavailable, sound still plays and saved clips are silent.
- **Results.** Each run opens at the top of the score panel, even after scrolling down to restart on a short screen.
- **Screen readers:** the canvas is labelled, and tricks and the final score are announced.

## Performance

As of [`e5843b6`](https://github.com/sean-m-higgins/seanmh.com/commit/e5843b6), paused runs and reduced-motion results draw once and redraw on resize. Audio updates continue. Recording a clip temporarily animates the replay, and an interrupted recording returns to the still under reduced motion. The lab keeps explicit frame-by-frame rendering for tests.

Bundle sizes measured December 23, 2026. `npm run test:bundle` enforces the two size limits.

| | Measured | Limit |
|---|---|---|
| JavaScript before the game loads (gzip) | 2.2 KB | 3 KB |
| Game chunks (gzip) | 328 KB | 420 KB |

On the development Mac at high quality, real play held 60 fps: 721 frames in 12 seconds, 2 of them late. The game starts at a quality level for the machine and then follows measured frame time, giving up resolution before detail (`render/quality.ts`).

On the live site the 3D title usually replaced the drawn placeholder 1.3 to 1.5 seconds after navigation. Two first-time loads took longer (one over 3.5 seconds, one 5.0); the cause is not yet known.

## Testing

The December 23 build passed 323 Vitest tests and 37 Playwright tests in Chrome. Coverage includes deterministic runs, challenge validation, replay seeking and camera framing, clip export, practice isolation, WebGPU and WebGL2, input, storage, audio fallbacks, reduced motion, no JavaScript and restart cleanup. The browser suite simulates the leaderboard Worker.

Additional Chrome checks covered 375×812, 768×1024 and 1440×900 layouts and playback of a two-second 1280×720 export. Real phones, Safari, Firefox, a physical gamepad and a screen reader still need testing. The tests do not run in CI yet.

## Local Development

```bash
cd ../wt/d-game   # worktree dir name predates the rename; branch is version/d-3d-game
npm install       # Node ≥ 22.22 (Astro 7.4)
npm run dev       # localhost:4321
npm run check && npm test && npm run build && npm run test:bundle
PORT=4447 npm run test:e2e   # any free port; the default 4324 clashes with a running preview
```

Cloudflare builds with the Node version in `.nvmrc` (22.23.2). The first deploy of this release failed because it still said 22.12.0, so raise it when a dependency needs newer Node.

For the [[Version Switcher]]/proxy flow, the dev proxy maps `d-3d-game` to port 4324 (`npm run preview -- --port 4324`). See [[Development]].
