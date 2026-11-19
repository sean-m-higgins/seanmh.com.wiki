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

sunny was released on November 19, 2026. It is the first film made in Blender rather than drawn on a canvas, and the first **portrait**: the wall says "Made by" instead of "Drawn by", and the notes under it are a synopsis. Sunny is a tripod cat (no right hind leg, a bob tail), and the model and all three gaits are built that way.

### Where the films appear elsewhere

- **[[Nexus]]:** the Films orb, with one glass moon per film linking to `/films/<slug>/`.
- **[[Casa Higgins|Gaudi]]:** the Growth (Woodshop), Courtyard (Art Room) and Eagle rooms each show a looping preview (`FilmPreview.astro`, with its own copies of the loops in `/film-previews/`) and a "Watch the full film" link to grain, gesso and ramp.
- **[[Scroll|Scroll Experience]]:** a coda below Contact plays the sunny feather-leap loop (its own copy in `/media/`) and links to `/films/sunny/`.

These are copies of each film's share loop, not embeds, so a re-rendered loop has to be copied to them by hand.

## Pages

- `/films/` is the collection: a numbered grid of posters, each linking to its film.
- `/films/<slug>/` is the museum wall (`FilmWall.astro`): a film index sidebar, a wall label ("Short film, 2026", duration, the model that drew it), the 1080 × 1080 silent video with a poster (and a chapters track for a how-to), an `NN / total` counter with previous/next links, and notes under the film — materials, tools and chapters for a how-to, a synopsis and facts for a story or portrait.
- Each film page carries `og:type video.other`, its poster as the OG image, and `VideoObject` structured data.
- All pages come from one catalog, `src/content/films.ts`, through a single `[slug]` template.

## Media

Each film ships as `public/<slug>.mp4`, `<slug>-poster.webp`, and a 720 px share loop as `<slug>-loop.mp4` and `<slug>-loop.gif`, served at `/films/<slug>.mp4` and so on. The how-tos also ship `<slug>.vtt` chapters. Each MP4 must be **20 MiB or less** (Pages rejects files over 25 MiB), and the release renderer enforces it.

**Byte ranges are not honoured.** As of November 19, 2026 (first seen November 17) the Pages origin answers a `Range` request for an MP4 with a full `200` instead of a `206`, on `pages.dev` directly as well as through the Worker. The Worker forwards `Range` untouched (covered by `test/worker.test.js`), so the fix belongs at the origin or in moving the media to R2 behind the Worker, which the films plan names as the fallback.

## The pipeline

### Drawn films (grain, gesso, ramp)

Every frame is a pure function of the frame index: no `Date`, `Math.random` or `requestAnimationFrame`. A headless Chrome draws each frame on a canvas and pipes PNGs into ffmpeg (`scripts/render-film.mjs`), producing H.264 High, yuv420p, `+faststart` at CRF 20–22.

The rule that keeps films inside the budget is **hold the shading, boil the line**: large hatched or painted areas are drawn once with a still generator, and only outlines and lettering boil (redraw with small jitter) on twos. With dense hatching boiling, a 60 s film came to about 21.5 MiB; with shading held, about 6.9 MiB. Colour belongs in masses, because 4:2:0 chroma subsampling greys out hue in 1 px lines.

### Blender films (sunny)

sunny is modelled, rigged, lit and animated in Blender 5.3 entirely from Python (`src/films/sunny/*.py`), run headless with EEVEE; there is no `.blend` file and nothing is keyframed by hand. Every pose is a pure function of scene time. EEVEE is not bit-exact (a handful of pixels differ by at most 2 of 255 levels), so its determinism check compares PSNR instead of a pixel hash. Held poses and soft surfaces compress well: 62.5 s comes to 7.5 MiB. A full release render takes about 48 minutes on the M1.

The branch `README.md` holds the film module contract, the measured facts per film, and the render commands for both pipelines.

## Reference photos

The photographs are reference only. They stay in `~/SoftLot/MyWebsite/film-refs/` or the gitignored `incoming/` and never enter git or a deploy.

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
