# Films

Version I (`version/i-films`) is **from life**, a collection of short animated films made entirely in code from Sean's own photographs and videos. It is named **Films** in visible surfaces; `i-films` is the internal identity only.

## Public contract

- Canonical URL: `https://seanmh.com/films/`, with one page per film at `/films/<slug>/`
- Pages origin: `https://seanmh-films.pages.dev` (project `seanmh-films`, git-connected to `version/i-films`)
- Version identity/header: `i-films`
- Routing: `/films/*` is resolved before `?v=` or `pv`; the public prefix is stripped at the origin boundary. `/films` permanently redirects to `/films/`. There is no `?v=i-films` alias.
- Discovery: linked from the [[Nexus]] (an orb plus one moon per film), from three [[Casa Higgins|Gaudi]] rooms, and from the sunny loop at the end of [[Scroll|Scroll Experience]]; included in the Worker-owned sitemap through `/films/sitemap-0.xml`
- Indexing: the apex path is indexable and self-canonical; the direct Pages origin returns `noindex`, which the Worker strips

Like [[Blueprint]] and [[Travel]], Films is a path namespace rather than a preference-selected homepage: it is absent from the Worker's `ROUTABLE` collection, and visiting it never sets or refreshes `pv`. Unlike them, it does **not** render the universe dial; its masthead has a plain "portfolio ↗" link back to `/`. The shared `VersionSwitcher.astro` sits in the tree unused, and `check-shared.mjs` does not cover this branch.

The Worker went live with the films path on November 17, 2026 (`main` commit `59f6099`).

## The collection

| Film | Subject | Kind | Length | Look |
|---|---|---|---|---|
| `grain` | a coffee table, built in a garage | how-to | 55.5 s | etched coloured pencil, one photographic glass pass |
| `gesso` | a canvas, built and painted in an apartment | how-to | 74 s | impasto with raking light |
| `ramp` | a portable wheelchair ramp, made as an Eagle Scout project | story | 89 s | lit cut-paper relief, moving on twos |
| `sunny` | a day with Sunny, the tripod cat | portrait | 62.5 s | felt-and-card miniature, built and rendered in Blender, posed on twos |
| `purr` | four cats through one day | loop, with sound | 300 s | warm lofi illustration: ink line, cel shading, painted light |

sunny was released on November 19, 2026. It is the first film made in Blender rather than drawn on a canvas, and the first **portrait**: the wall says "Made by" instead of "Drawn by", and the notes under it are a synopsis.

### sunny, as designed

- **Subject.** One day with Sunny in the apartment, from the first patch of morning sun to a nap in the last one, in nine scenes: morning, hello, throw, fetch, feather, hallway, window, lamp, sunny. Every beat is a moment in Sean's own videos of him (in `~/SoftLot/MyWebsite/film-sunny-pics/`, with contact sheets in `film-refs/sunny/`); the day's order is the film's own.
- **Sunny is a tripod.** No right hind leg (the hip is a smooth round), a stronger left hind leg nearer the midline, and a two-segment bob tail. He hops: the front legs step in turn and the one hind leg skips forward. The three gaits are a hopping walk, a rocking canter and a one-leg-launch gallop, each giving every paw stance travel in proportion to its own duty so no paw slides. The grey cat in the hallway keeps four legs and a full tail.
- **The anchor and the clock.** A patch of light in every scene; its colour carries the day from pale gold through white noon, amber, blue dusk and a violet-and-red lamp to one last warm patch. The film opens on the empty patch and ends in it with Sunny asleep.
- **The look.** Look A, a felt miniature with card sets and shallow depth of field, chosen over papercraft (lost the coat markings) and toon (lost the sun patch). A later pass added fur that carries the markings, a mouth, wood floors, looped rugs, dust in the air for visible light, and a bloom and vignette grade.
- **People.** Sean appears only as a pair of purple socks and a hand on a wand.
- **The share loop** is the feather leap from scene 5.

purr was released on November 27, 2026. It is the first film with **sound** and the first **loop**: the wall plays it unmuted with `loop`, and the footer says "with sound · loops" instead of "silent". The same day it was remade at five minutes, drawn by Claude Fable 5.2 (the first cut, two minutes long, was Claude Opus 5.5's).

### purr, as designed

- **Subject.** The cats of Sean's life: Sunny (the tabby, a tripod with a bob, as always), a Russian blue, a black cat and a grey-and-white tabby, through one day in eighteen scenes of 15 s (the rain and the night run 30 s): dawn, sill, breakfast, sunpatch, balcony, garden, quilt, piano, fish, rain, box, sunset, dusk, record, stove, desk, house, night. At night all four sleep together on the sofa and the lamp goes out. The inspiration was two lofi cat videos in `inspiration/`: one for the structure (one calm cat, one small action, a held camera per shot), one for the look.
- **No seam.** Each scene draws from its own clock and can run before it starts; the last 1.25 s of each scene dissolves into the next, already running, and night dissolves into morning the same way, so the loop point is just a frame of a dissolve.
- **The look.** Drawn on a canvas in JavaScript: a warm brown ink line, flat colour with a cel-shade crescent and a highlight crescent cut against each scene's light, held sets, blurred near and far planes, and a per-scene light grade. Nothing boils; the cats move on twos.
- **Sound.** A felt piano with bass, brushes, an electric-piano pad, strings and a celesta in D♭, 64 BPM, 80 bars, exactly 300 s, four bars per 15 s. It follows the day (solo piano at dawn and at night, a nocturne on the piano scene, a trio for the record, fullest at golden hour) and its last chord turns into its first. The metronome, the kneading, the pencil taps and the lamp going out land on the beat. Written in Python and numpy (`src/films/purr/music/`); every tail past 300 s is wrapped onto bar 1. Muxed as AAC 128 kb/s at −18 LUFS. Checked by rule and measurement; not yet auditioned by a person.
- **Budget.** Five minutes at a fixed CRF would be about 30 MiB. Dissolves move on twos, and the release is encoded in two passes to a size (`render-film.mjs --fit 19.5`): 19.45 MiB.
- **Words.** None, except the credit line written small over the night's last seconds.
- **The share loop** is the sunpatch scene dissolving into itself (15 s).
- **Plan:** `plans/film-purr.html` on `main`.

### Where the films appear elsewhere

- **[[Nexus]]:** the Films orb, with one glass moon per film linking to `/films/<slug>/`.
- **[[Casa Higgins|Gaudi]]:** the Growth (Woodshop), Courtyard (Art Room) and Eagle rooms each show a looping preview (`FilmPreview.astro`, with its own copies of the loops in `/film-previews/`) and a "Watch the full film" link to grain, gesso and ramp.
- **[[Scroll|Scroll Experience]]:** a coda below Contact plays the sunny feather-leap loop (its own copy in `/media/`) and links to `/films/sunny/`.

These are copies of each film's share loop, not embeds, so a re-rendered loop has to be copied to them by hand.

## Pages

- `/films/` is the collection: a numbered grid of posters, each linking to its film.
- `/films/<slug>/` is the museum wall (`FilmWall.astro`): a film index sidebar, a wall label ("Short film, 2026", duration, the model that drew it), the 1080 × 1080 video (silent, except purr) with a poster (and a chapters track for a how-to), an `NN / total` counter with previous/next links, and notes under the film — materials, tools and chapters for a how-to, a synopsis and facts for a story or portrait.
- Each film page carries `og:type video.other`, its poster as the OG image, and `VideoObject` structured data.
- All pages come from one catalog, `src/content/films.ts`, through a single `[slug]` template.

## Media

Each film ships as `public/<slug>.mp4`, `<slug>-poster.webp`, and a 720 px share loop as `<slug>-loop.mp4` and `<slug>-loop.gif`, served at `/films/<slug>.mp4` and so on. The how-tos also ship `<slug>.vtt` chapters. Each MP4 must be **20 MiB or less** (Pages rejects files over 25 MiB), and the release renderer enforces it.

**Seeking goes through the edge cache.** Cloudflare Pages ignores `Range` on every file and always answers `200` with the whole body, so a `<video>` served straight from it cannot seek without downloading everything. For `GET /films/*.mp4` the [[Cloudflare Worker]] instead asks the origin for the file's `ETag` (a `HEAD`), stores the whole MP4 once in the Workers Cache API under `<path>?etag=<etag>`, and lets `cache.match()` cut the requested range into a `206` (or answer `If-None-Match` with `304`). A film re-rendered under the same name has a new ETag and so a new entry. If the origin has no ETag, the fetch fails, or the cache misses after a store, the request falls back to the plain proxy. The cache is per data centre, so the first request for a film in each location waits while the whole file is stored. R2 was the planned fallback, but it is not enabled on the account and is not needed.

## The pipeline

### Drawn films (grain, gesso, ramp, purr)

Every frame is a pure function of the frame index: no `Date`, `Math.random` or `requestAnimationFrame`. A headless Chrome draws each frame on a canvas and pipes PNGs into ffmpeg (`scripts/render-film.mjs`), producing H.264 High, yuv420p, `+faststart` at CRF 20–22.

The rule that keeps films inside the budget is **hold the shading, boil the line**: large hatched or painted areas are drawn once with a still generator, and only outlines and lettering boil (redraw with small jitter) on twos. With dense hatching boiling, a 60 s film came to about 21.5 MiB; with shading held, about 6.9 MiB. Colour belongs in masses, because 4:2:0 chroma subsampling greys out hue in 1 px lines.

### Blender films (sunny)

sunny is modelled, rigged, lit and animated in Blender 5.3 entirely from Python (`src/films/sunny/*.py`), run headless with EEVEE; there is no `.blend` file and nothing is keyframed by hand. Every pose is a pure function of scene time. EEVEE is not bit-exact (a handful of pixels differ by at most 2 of 255 levels), so its determinism check compares PSNR instead of a pixel hash. Held poses and soft surfaces compress well: 62.5 s comes to 7.5 MiB. A full release render takes about 48 minutes on the M1.

The branch `README.md` holds the film module contract, the measured facts per film, and the render commands for both pipelines.

## The series grammar

**from life** is a drawing term: drawn from direct observation. Every film is made from Sean's own photos or videos of something real; nothing is invented. Titles are lowercase against sentence-case chrome. The form follows the Kengo Works films (`dew`, `answer`) surveyed in `.inspiration`.

- **Frame.** 1080 × 1080, 24 fps, silent (purr, a loop, is the one film with sound), about 45–90 s (purr runs five minutes). Motion is on twos: drawn films reseed their line jitter every second frame so the line boils; sunny holds each pose for two frames like stop motion.
- **The anchor.** One element holds a fixed screen position for the whole film, and cuts match on it. grain uses a carpenter's pencil mark, gesso the canvas rectangle, and sunny a patch of light.
- **Two registers** in the drawn films: warm *bench* scenes that show the making, and navy *drawing* scenes that carry measurements, cut lists and plans.
- **One look per film**, on one shared toolkit: grain is etched coloured pencil, gesso is impasto with raking light, ramp is lit cut paper, sunny is a felt-and-card miniature.
- **Rationed words.** At most about 12 real words per film, lowercase, no more than four per caption; how-to captions are step verbs (*measure twice*). Dimensions may appear as drawn callouts.
- **Shape.** The last frame rhymes with the first; each film is built backwards from its final image.
- **Signature.** Each film signs itself on its last frame: `<title> · claude <model> · <year>`. The wall label credits the same model.
- **Film and page split the job.** The film carries the sequence and the feeling; the page carries the recipe (materials, tools, chapter links into the film) or, for a story or portrait, the synopsis and facts.

## Making a film

Each film runs through gates, and Sean approves each one before the next starts:

1. **Intake.** Photos or video go in the gitignored `incoming/<slug>/` or `~/SoftLot/MyWebsite/film-refs/<slug>/`, as reference copies (video as contact sheets and key frames).
2. **Photo log and facts.** Record what each source shows. **No fact is drawn until Sean has confirmed it.**
3. **Storyboard.** Every scene with its duration, register, caption, anchor position and source. It stays local.
4. **Style frames.** Three finished stills in candidate looks; Sean picks one.
5. **The film and its release render**, within the 20 MiB budget, with poster, loop and (for a how-to) chapters.
6. **Release**, following [Adding a film](#adding-a-film).

Per film, Sean provides 15–40 photos (or video) that cover every step, a facts sheet (dimensions, materials, dates, people, whatever the film will state), and the model to credit. The session prompts in `seanmh.com/prompts/` start every film session: `00-shared-brief.md` first, then the film's own prompt.

## Guardrails

- Reference photos and videos never enter git, a deploy, or a frame of a film.
- No faces or likeness of a person; Sean appears as hands or socks at most.
- No link to a film is published before its page is live.
- The path app never reads or sets `pv`, and `a-scroll` stays the canonical default.
- Every committed MP4 stays within 20 MiB.

## Local development

Node 22.12 or newer. Preview the Astro site on port **4330** and the film stage (scrubber, frame counter) on **4340**:

```bash
npm test
npm run film:preview                         # http://127.0.0.1:4340/tools/stage.html?film=<slug>
npm run film:render -- <slug> --release      # public/<slug>.mp4 + poster + vtt, budget enforced
npm run check && npm run build
npm run preview -- --port 4330
```

Run `scripts/dev-proxy.mjs` from the `main` checkout to see it at `http://localhost:8787/films/`.

## Adding a film

1. Write the film in `src/films/<slug>/` and render a release.
2. Add its entry to `src/content/films.ts` (and the `slug` union); the collection page's count copy is hand-written, so update it too.
3. Push `version/i-films` (a production deploy) and confirm `/films/<slug>/` returns 200.
4. Only then add a moon to the Films entry in the Nexus catalog (`version/nexus`, `src/content/versions.ts`), which is a static copy of the films catalog, and push `version/nexus`. A moon pushed first links to a 404.
5. If the film's loop should appear on Casa Higgins or Scroll, copy it there (`h-gaudi` `public/film-previews/`, `a-scroll` `public/media/`); those are copies, not links to `/films/`.
