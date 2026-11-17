# Films

Version I (`version/i-films`) is **from life**, a collection of short animated films drawn entirely in code from Sean's build photographs. It is named **Films** in visible surfaces; `i-films` is the internal identity only.

## Public contract

- Canonical URL: `https://seanmh.com/films/`, with one page per film at `/films/<slug>/`
- Pages origin: `https://seanmh-films.pages.dev` (project `seanmh-films`, git-connected to `version/i-films`)
- Version identity/header: `i-films`
- Routing: `/films/*` is resolved before `?v=` or `pv`; the public prefix is stripped at the origin boundary. `/films` permanently redirects to `/films/`. There is no `?v=i-films` alias.
- Discovery: linked from the [[Nexus]] (an orb plus one moon per film) and included in the Worker-owned sitemap through `/films/sitemap-0.xml`
- Indexing: the apex path is indexable and self-canonical; the direct Pages origin returns `noindex`, which the Worker strips

Like [[Blueprint]] and [[Travel]], Films is a path namespace rather than a preference-selected homepage: it is absent from the Worker's `ROUTABLE` collection, and visiting it never sets or refreshes `pv`. Unlike them, it does **not** render the universe dial; its masthead has a plain "portfolio ↗" link back to `/`. The shared `VersionSwitcher.astro` sits in the tree unused, and `check-shared.mjs` does not cover this branch.

The Worker went live with the films path on November 17, 2026 (`main` commit `59f6099`).

## The collection

| Film | Subject | Kind | Length | Look |
|---|---|---|---|---|
| `grain` | a coffee table, built in a garage | how-to | 55.5 s | etched coloured pencil, one photographic glass pass |
| `gesso` | a canvas, built and painted in an apartment | how-to | 74 s | impasto with raking light |
| `ramp` | a portable wheelchair ramp, made as an Eagle Scout project | story | 89 s | lit cut-paper relief, moving on twos |

A fourth film, `sunny`, is in progress on the branch (Blender-rendered draft scripts). It is not yet in `src/content/films.ts`, so `/films/sunny/` returns 404 even though the Nexus already shows its moon.

## Pages

- `/films/` is the collection: a numbered grid of posters, each linking to its film.
- `/films/<slug>/` is the museum wall (`FilmWall.astro`): a film index sidebar, a wall label ("Short film, 2026", duration, the model that drew it), the 1080 × 1080 silent video with a poster and a chapters track, an `NN / total` counter with previous/next links, and notes under the film — materials, tools and chapters for a how-to, a synopsis and facts for a story.
- Each film page carries `og:type video.other`, its poster as the OG image, and `VideoObject` structured data.
- All pages come from one catalog, `src/content/films.ts`, through a single `[slug]` template.

## Media

Each film ships as `public/<slug>.mp4`, `<slug>-poster.webp` and `<slug>.vtt`, served at `/films/<slug>.mp4`. Each MP4 must be **20 MiB or less** (Pages rejects files over 25 MiB), and the release renderer enforces it.

**Byte ranges are not honoured.** As of November 17, 2026 the Pages origin answers a `Range` request for an MP4 with a full `200` instead of a `206`, on `pages.dev` directly as well as through the Worker. The Worker forwards `Range` untouched (covered by `test/worker.test.js`), so the fix belongs at the origin or in moving the media to R2 behind the Worker, which the films plan names as the fallback.

## The pipeline

Every frame is a pure function of the frame index: no `Date`, `Math.random` or `requestAnimationFrame`. A headless Chrome draws each frame on a canvas and pipes PNGs into ffmpeg (`scripts/render-film.mjs`), producing H.264 High, yuv420p, `+faststart` at CRF 20–22.

The rule that keeps films inside the budget is **hold the shading, boil the line**: large hatched or painted areas are drawn once with a still generator, and only outlines and lettering boil (redraw with small jitter) on twos. With dense hatching boiling, a 60 s film came to about 21.5 MiB; with shading held, about 6.9 MiB. Colour belongs in masses, because 4:2:0 chroma subsampling greys out hue in 1 px lines.

The branch `README.md` holds the film module contract, the measured facts per film, and the render commands.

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

1. Write the film module in `src/films/<slug>/` and render a release.
2. Add its entry to `src/content/films.ts` (and the `slug` union).
3. Add a moon to the Films entry in the Nexus catalog (`version/nexus`, `src/content/versions.ts`), which is a static copy of the films catalog.
4. Push `version/i-films` (a production deploy), then push `version/nexus`.
