# Travel

Version G (`version/g-travel`) is the travel archive for seanmh.com: an interactive globe over a set of journeys, each with a journal page and a photographic edit. It is named **Travel** in every visible surface; `g-travel` is the internal identity only.

## Public contract

- Canonical URL: `https://seanmh.com/travel/`
- Pages origin: `https://seanmh-travel.pages.dev`
- Branch: `version/g-travel`
- Version identity/header: `g-travel`
- Routing: `/travel/*` is resolved before `?v=` or `pv`; the public prefix is stripped at the origin boundary
- Discovery: linked from the Nexus and included in the Worker-owned sitemap
- Indexing: the apex path is indexable and self-canonical; the direct Pages origin returns `noindex`, which the Worker strips

Like [[Blueprint]], Travel is a path namespace rather than a preference-selected homepage: it is absent from the universe dial's pills and from the Worker's `ROUTABLE` collection, and visiting it never sets or refreshes `pv`. Unlike Blueprint, it keeps `/?v=g-travel` as a **non-sticky 302 redirect** to `/travel/`, so the familiar entry point still works without becoming a stored preference.

Travel does render the dial itself — see [[Version Switcher]] — so a visitor can leave for Scroll, Card or Terminal without going back through the portfolio.

## Experience

The landing page opens on an interactive atlas. A Three.js globe bakes the world-atlas topology into a 2048×1024 canvas texture at runtime, shading visited countries and drawing a marker over each journey's anchor. Published routes are drawn as great-circle tubes in the journey's own colour; selecting a country reveals its journeys, and a country holding more than one offers a **Show this route** control so the lines can be read apart.

Below the globe, a country index lists every visited country with its journey count, and each journey then gets a full-width illustrated card leading into its journal.

### The journeys

| # | Journey | Dates | Route |
|---|---------|-------|-------|
| 001 | Barcelona to Madrid (Spain) | June 9–19, 2014 | Barcelona → Pamplona → Bilbao → San Sebastián → Burgos → Segovia → Madrid → Toledo |
| 002 | Madrid to Barcelona (Spain) | February 14–25, 2025 | Madrid → Seville → Valencia → Barcelona |
| 003 | The Coast by way of the Alps (France) | March 19–31, 2026 | Nice → Marseille → Montpellier → French Alps → Marseille → Nice → Monaco |
| 004 | Oslo to Lofoten (Norway) | August 19–25, 2026 | Route pending confirmation |

Monaco is a waypoint on the France route rather than a visited country: the 110m atlas carries no geometry small enough to shade it, so the country count reads three.

## Content model

Everything lives in `src/content/trips.ts`:

- **`countries`** — only countries the atlas can actually shade. A country absent from the topology belongs on a route, not here.
- **`trips`** — ordered newest first, which is the order the home page reads. Each record carries its own `number` (assigned by when the journey happened), headline, intro, closing note, anchor, accent, and links.
- **`route.published`** — the integrity gate. A pre-trip plan is *not* evidence of the route travelled, so a route stays unpublished until its actual stops are confirmed, and the globe draws nothing for it. Norway is currently the only unpublished route.

`validateTravelData` in `src/scripts/globe-utils.mjs` runs at build time from `TravelGlobe.astro` and **throws**, so a broken record fails the build rather than shipping. It rejects duplicate slugs, unknown country codes, out-of-range coordinates, malformed route colours, a colour reused within one country, and a published route with fewer than two waypoints.

## Journal pages

Each journey has two pages, both generated from one template over `getStaticPaths`:

- `src/pages/[trip]/index.astro` — the journal
- `src/pages/[trip]/photos.astro` — the contact sheet

`TripMap.astro` draws each journal's map **at build time** from the same world-atlas topology the globe uses, so a new trip gets its map from its waypoints with no hand-authored silhouette and no atlas shipped to the browser. The frame is fitted to the route rather than the country, because Spain's outline carries the Canaries and Norway's carries Svalbard, either of which would push the route into a corner; neighbouring land is drawn too so coastlines read correctly. Labels are pushed apart where stops crowd — Bilbao and San Sebastián, Nice and Monaco — with a leader line when one moves.

A journey without a preserved plan shows a **No itinerary** panel instead of the download door. Only Norway carries a document today.

## Photographs

Galleries are keyed by trip slug in `src/content/photos.ts` and are all currently empty; the template renders an empty contact sheet naming that trip's own stops until frames are added.

Privacy is part of the pipeline. `scripts/prepare-photos.mjs` calls `.rotate()` and never `withMetadata()`, so EXIF — including GPS — is dropped from every derivative. Originals stay in a gitignored `incoming/` directory and never reach the repository. Public location labels are authored by hand and never derived from EXIF.

## Progressive enhancement

- The atlas copy, country index, journey cards and every journal page are static HTML and work with no JavaScript.
- The globe is deferred behind `requestIdleCallback` and never blocks first paint.
- A static SVG poster stands in when WebGL is unavailable, when the module fails to load, and when the context is lost after a successful boot.
- The camera widens its field of view on portrait canvases, so the globe is never clipped on a narrow laptop or a phone.
- Reduced motion stops the globe's auto-rotation.

## Local development

Build and preview the branch on port 4328, then use the main worktree's dev proxy and open `http://localhost:8787/travel/`. The proxy mirrors production path stripping, cookie isolation, redirect rewriting, and public cache behavior.

The archived Norway plan is served from `public/norway-2026/downloads/`. Cloudflare Pages strips the `.html` extension with a 308 and the Worker rewrites the `Location` back under `/travel`, so the link resolves in two hops; the PDF is served directly.

## Adding a journey

1. Add the trip to `src/content/trips.ts`, and any newly visited country to `countries`.
2. Give the route a colour no other journey uses **in the same country**, or the validator will refuse the build.
3. Leave `route.published` false until the actual stops are confirmed. Publishing it draws the line on the globe and the journal map.
4. Put source photos in the gitignored `incoming/<trip>/` and run `npm run photos:prepare -- incoming/<trip> src/assets/trips/<trip>`.
5. Author alt text, captions, and any public location labels in the photo manifest under the trip's slug.
6. Add an artwork branch for the new slug in `TripArtwork.astro`; without one the home card renders no illustration.
7. The journal, contact sheet, sitemap entry and globe marker all follow automatically. The Worker's hardcoded edge sitemap on `main` is separate and needs the new URLs added by hand.
