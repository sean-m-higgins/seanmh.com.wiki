# Counter Game (e-2d-game)

`version/e-2d-game` is the sixth standalone version and the second that isn't a portfolio: **COUNTER**, a 2D boxing score-attack game. Read the opponent's telegraph, slip or duck, then fire back inside the opening the dodge buys you, and follow the counter with a combination. Clean counters build a chain multiplier *and* the opponent's heat, so the game speeds up exactly as fast as you get good at it. The only portfolio content on the page is a corner link back to [[Nexus]] and the [[Halfpipe Game]].

Where the halfpipe is three.js, this one is **Canvas 2D printed through a small raw WebGL2 shader, with DOM overlays** — no three.js, no bitmap assets, no models, no audio samples. It is the companion piece the `d-3d-` prefix was reserving room for. The temporary build spec has been retired; this page is the durable implementation record and unfinished follow-ups live in `plans/plan.html` on `main`.

> **December 23, 2026** • [Play Counter](https://seanmh.com/?v=e-2d-game). Commit `5007a23` adds opponent habits, instant replay, the training gym and timed combinations. Astro checks, the production build, 120 unit tests and 40 Chrome tests passed.

> - The **`seanmh-2d-game`** Pages project is git-connected to `version/e-2d-game` and serving [seanmh-2d-game.pages.dev](https://seanmh-2d-game.pages.dev); auto-deploys on push.
> - `GET /api/score/boxing` answers `{"top":[]}` from the deployed Worker, isolated from the halfpipe's `/api/score`.
>
> **Routing decision:** same posture as [[Nexus]] and the [[Halfpipe Game]]. `e-2d-game` is in `ROUTABLE` but **not** in `VERSIONS`, so it can never be the `DEFAULT_VERSION` handed to a visitor who did not ask for it. See [[Cloudflare Worker]].

## The Game

**Loop:** title → touch gloves → read punches until the pressure meter empties → score, personal best, delta, tallies → `R` (or tap an empty part of the card) to go again. No menu between the final bell and the next bout. The first bout of a visit holds for 2 seconds before the bell so the player can look around; a rematch holds for 0.5. No bout time passes in either.

**Controls:** `←`/`A` slip left, `→`/`D` slip right, `↓`/`S` duck, `Space`/`J` counter, `Esc`/`P` pause, `R` restart, `M` sound. On touch, four persistent ringside buttons, or swipe to defend and tap the picture to counter. Gamepad: d-pad or stick, bottom face button, start to pause. Losing window focus or hiding the tab pauses the bout.

**The exchange:** the opponent telegraphs one of three punches — left straight (slip right), right straight (slip left), or hook (duck). Defending correctly inside the defense window opens a short counter window; pressing counter inside that window scores. A landed counter leaves the opponent open to a combination (below). Defending without countering avoids damage but scores nothing, which is the rule that stops turtling.

### Punch timing

After a dodge, the counter window starts at 390 ms and narrows to 190 ms at full heat after warmup. A perfect counter lands with 45–105 ms left.

Once the counter lands, the same four controls each throw a fixed punch. Touch buttons change labels during the opening.

| Punch | Keys | Travel time |
|---|---|---|
| Jab | Space or J | 125 ms |
| Body shot | ↓ or S | 175 ms |
| Overhand | → or D | 225 ms |
| Left hook | ← or A | 250 ms |

Start the combination within 420 ms, or 160 ms during a flurry. All follow-ups must land within 1.05 seconds of the counter. Inputs queue while gloves are moving. Travel times add up, so Ship It spends 825 ms on punches and leaves 225 ms for the first input and any gaps. Presses spaced 125–190 ms apart earn the crisp bonus.

A wrong punch ends the opening. Only a complete named sequence earns a finisher. No sequence may be a prefix of another.

| Named combination | After a counter |
|---|---|
| Hotfix | `←` `→` `Space` |
| Rollback | `→` `←` `↓` |
| Force Push | `↓` `↓` `Space` |
| Full Stack | `↓` `←` `→` `Space` |
| Code Freeze | `Space` `Space` `↓` `←` |
| Ship It | `Space` `→` `←` `→` |

The pause card lists them and marks the ones this player has landed.

**Failure:** the **pressure meter is the run clock**. It drains continuously, refills on counters, drops hard on a hit, and ends the bout at zero. Passive play loses slowly by design.

**Scoring:**

```
counter = 100 × timing (1.5× perfect, else 1×) × chain     (chain +0.2 per counter, capped 4×)
follow-up = (50 ordinary or 200 finisher) × timing (1.5× crisp, else 1×) × chain
```

Follow-ups use the current multiplier without increasing chain or heat.

Chain resets on a hit, a wrong guess, or a counter whiff.

**Escalation** is a single `heat` value: every clean counter raises it, every hit lowers it. Heat shortens telegraphs, narrows both windows, and starts scheduling two- and three-punch flurries. Taking a hit drops heat and buys a longer recovery beat, so the game self-corrects instead of spiralling.

### Opponents, practice and replay

Ten notches put an opponent down. Each counter earns one and a named finisher adds two. After a 2.6-second knockdown the roster advances through Off-By-One, Kid Latency, Merge Conflict, Null Pointer, Big Legacy and Friday Deploy, then repeats. Each boxer favors certain attacks. A preferred follow-up occurs 75% of the time when available. Pause for a scouting tip. Timing and scoring rules are shared across the roster.

Choose **Training gym** to repeat a defense and counter or drill one of the six combinations. Each combo drill begins with a duck and counter. The gym shows punch costs and the next inputs, distinguishes wrong order from late timing, and counts completed reps. Pause to switch drills. Practice has unlimited pressure and leaves personal records, unlocks, ranked seeds and leaderboard submissions untouched.

After the bell, **Replay** shows one exchange at half speed. It selects the last knockdown, then falls back to the highest-scoring combo, best counter or last hit or exchange. Escape or Stop Replay returns to the scorecard. Rematch remains available throughout. The clip stays in memory until the next bout. Players can also save or share a 1200 × 1600 PNG fight poster.

## Difficulty and the Opening Warmup

The first playable pass was **too hard**, and simulation showed the reason was counter-intuitive: the dominant killer was reacting *too fast*, not too slow. The defense window originally covered only the last 0.48s of a 0.88s telegraph, so a correct read at 0.3s registered as an early press and cost a full third of the pressure bar. Early hits outnumbered late hits roughly 115-to-4 for an average player.

Every bout now opens with a **30-second warmup**, decaying on an eased (`x²`) curve to full difficulty:

- the defense window covers nearly the whole telegraph, so a fast correct read is never punished
- the counter opening is widened
- heat accumulates at a fraction of its normal rate

In the original warmup tests against a reaction-time player model, sub-15-second washouts fell from **68% → 18%** for an average player and **27% → 2%** for a quick one, while expert runs stayed at ~83s.

The warmup is a pure function of elapsed bout time, so **every player gets the identical ramp** and global scores stay directly comparable. There is deliberately no difficulty setting.

A second tuning pass fixed the opposite problem: the late-bout drain ramp used to plateau below the maximum rate a flawless player could earn pressure, so a good player's bout **never ended**. The ramp now provably outruns even perfect flurry countering, so every bout terminates well inside the leaderboard's 300s plausibility ceiling. `test/combat.test.mjs` guards this with a flawless-run regression test.

## Files

All game code is under `src/scripts/game/`.

| File | Role |
|---|---|
| `combat.ts` | **Pure** state machine: phases, defense/counter resolution, scoring, heat, warmup, knockdowns. No DOM. |
| `combos.ts` | Punch mapping and six named combinations |
| `gym.ts`, `replay.ts` | Practice drills, feedback and in-memory highlights |
| `tuning.ts` | **Every balance number in one file** |
| `roster.ts`, `rng.ts` | The six opponents; seeded PRNG |
| `loop.ts` | Fixed 120 Hz steps, plus hit-stop and slow motion that never touch bout time |
| `main.ts` | Modes (`title`, `bout`, `paused`, `over` on `body[data-mode]`) and wiring |
| `input.ts` | Keyboard, touch buttons, swipes, gamepad |
| `bot.ts` | Plays the title screen and the balance tests |
| `render/` | `scene.ts` sets the order; `fighters.ts` and `rig.ts` pose and draw the boxers; `arena.ts` and `crowd.ts` draw the house; `cue.ts` the signs; `print.ts` is the press; `inks.ts` the three inks |
| `audio/` | Synthesised band, crowd, punches and mix, directed by the fight |
| `hud.ts`, `leaderboard.ts`, `poster.ts`, `storage.ts`, `wood-type.ts` | Readouts and coaching, `/api/score/boxing` client, souvenir, localStorage bests, poster lettering |
| `src/components/*.astro`, `src/layouts/GameLayout.astro` | DOM screens and the fullscreen layout; no dial, no nav/footer |
| `test/`, `e2e/` | 120 unit tests (`npm test`) and 40 Playwright tests (`npm run test:e2e`) |

Because `combat.ts` is pure and DOM-free, the whole scoring and pacing model is unit-testable and can be driven headlessly — which is how the difficulty above was measured. In dev builds `window.__counter` can stage any moment: `state()`, `set()`, `mode()`, `freeze()`, `step()`, `event()`.

## Look

A living screen-printed fight poster in three spot inks on black stock: `#17130f` stock, `#d33e2d` red, `#f2e8d5` cream, `#ffd166` gold. Gold means the opening (follow-ups included) and perfect timing, nothing else.

The canvas is painted as ink *densities*, one color channel per plate. A raw WebGL2 shader (`render/print.ts`) then prints the plates every frame: halftone dots, slight misregistration, paper grain. Without WebGL2 the same drawing shows in flat color. Type is League Gothic and JetBrains Mono, self-hosted.

There are no large rotating patterns and no strobing: an early version had a rotating sunburst behind the title, **removed for being dizzying**. A unit test keeps the ringside flashes under three per second. `prefers-reduced-motion` stills the title and drops camera pushes, shake and the walk-on. If the setting changes mid-visit, the arena follows only after a reload.

## Layout and navigation

The title keeps the Halfpipe and Nexus links above the large lettering while the game loads. Without JavaScript the instructions and links remain available, and a short explanation replaces the start button.

The title grid reserves space for the instructions above Touch Gloves. The textured lettering has extra space around the glyphs, including the comma in the final score. Long opponent introductions can wrap on narrow phones. The results card scrolls on small screens.

Chrome checks covered widths from 320 to 1920 pixels, including 1280 × 720 and 1366 × 768 where the instructions used to overlap the start button. The browser suite checks link targets during startup and layout at multiple widths.

## Mobile

- **Safe areas matter here.** `GameLayout` sets `viewport-fit=cover`, so the HUD, controls and screens position against `env(safe-area-inset-*)`.
- **CSS places the picture.** `#stage` is an empty box that CSS sizes for each mode and screen; `render/layout.ts` fits the ring into it. There is no HUD height to keep in step in code any more.
- On phones, making the top ten puts the initials form directly under the score, above the restart button, and the button does not move when the board answers.

## Leaderboard

Local-first, same posture as the halfpipe: `localStorage` under `seanmh:e-2d-game:counter:v1` holds personal best, daily best, recent runs, and the named combinations landed; storage failures never block play.

Global: a top 10 backed by **`/api/score/boxing`** — a separate endpoint, a separate `bx:top` KV key, and a separate rate-limit namespace from the halfpipe's `/api/score`, so neither game can write onto the other's board or exhaust its limit. The panel hides itself when the endpoint doesn't answer, so `.pages.dev` direct access and local dev stay fully playable. See [[Cloudflare Worker]] → `/api/score/boxing`. The `counters` field carries counters and follow-ups added together, because the Worker checks the score against the number of scoring punches.

## Performance

Measured in December 2026, during the rebuild:

- **47.9 KB gz** of script to start a bout, up from ~7.7 KB before the rebuild, plus a 1.7 KB poster chunk loaded on demand. An end-to-end test fails above 48 KB. No game or audio libraries, and no third-party requests.
- Chrome on an M1 at 1440 × 900 @2x: 2.1 ms median per frame, 60 fps. WebKit and Firefox take about 9 ms and hold 60 fps by drawing a smaller plate.

## Local Development

```bash
cd ../wt/e-game
npm install       # Node 22.23.2 (.nvmrc); Astro 7.4.1 will not build on 22.12
npm run dev       # localhost:4321
npm test          # 120 unit tests
npm run check     # astro check — the type gate
npm run test:e2e  # builds, then 40 tests in the installed Chrome (port 4410)
```

For the [[Version Switcher]]/proxy flow the dev proxy maps `e-2d-game` to port 4326 (`npm run preview -- --port 4326`). See [[Development]].

Feel-tuning lives entirely in `src/scripts/game/tuning.ts`; the warmup and drain-ramp constants there are the ones worth touching first.

## Known Gaps

- **No real-device playtest yet.** Browser tests cover Chrome at phone, tablet and desktop sizes, with simulated touch and gamepad input. Real phones, the Safari app, a physical gamepad, vibration and the phone share sheet are unverified.
- **Nobody has judged the sound by ear.** Loudness, peaks and latency were measured only.
- **Four moderate `npm audit` advisories.** Clearing them needs a newer Astro, which needs Node 22.23.4.
- **No dial by design.** The branch remains inside the shared content contract and enforced by `check-shared.mjs`, but `GameLayout` does not render the portfolio dial. The games were removed from the shared dial in the current branch tips; Nexus is the intended discovery hub. `transitions.css` is still imported, so its game transition rules ship but remain inert on this standalone layout.
- **Discovery can still be reviewed.** Counter is linked from Nexus and reciprocally from Halfpipe. If another in-product entry is desired, decide it as a navigation/product change without putting a game back into the résumé-version rotation.
