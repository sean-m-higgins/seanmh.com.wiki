# Travel

Version G (`version/g-travel`) is the travel archive for seanmh.com: an interactive globe over a set of journeys, each with a journal page and a photographic edit, plus a lighter layer of places across the United States. It is named **Travel** in every visible surface; `g-travel` is the internal identity only.

## Public contract

- Canonical URL: `https://seanmh.com/travel/`
- Pages origin: `https://seanmh-travel.pages.dev`
- Branch: `version/g-travel`
- Version identity/header: `g-travel`
- Routing: `/travel/*` is resolved before `?v=` or `pv`; the public prefix is stripped at the origin boundary
- Discovery: linked from the Nexus; the Worker's edge sitemap index points at Travel's own generated `/travel/sitemap-0.xml`, which lists the landing page and every journal and gallery
- Indexing: the apex path is indexable and self-canonical; the direct Pages origin returns `noindex`, which the Worker strips

Like [[Blueprint]], Travel is a path namespace rather than a preference-selected homepage: it is absent from the universe dial's pills and from the Worker's `ROUTABLE` collection, and visiting it never sets or refreshes `pv`. Unlike Blueprint, it keeps `/?v=g-travel` as a **non-sticky 302 redirect** to `/travel/`, so the familiar entry point still works without becoming a stored preference.

Travel does render the dial itself — see [[Version Switcher]] — so a visitor can leave for Scroll, Card or Terminal without going back through the portfolio.

## Experience

The landing page opens on an interactive atlas. A Three.js globe bakes the world-atlas topology into a 2048×1024 canvas texture at runtime, shading visited countries and drawing a marker over each journey's anchor. Published routes are drawn as great-circle tubes in the journey's own colour; selecting a country reveals its journeys, and a country holding more than one offers a **Show this route** control so the lines can be read apart.

The United States is drawn differently: each visited state is shaded, and each place is a hairline beam rising from the surface (see [United States places](#united-states-places)). The atlas stats count countries, journeys and places.

Below the globe, a country index lists every visited country, in the order Sean first reached it, with its journey count (the United States reads "42 places · 25 states"), and each journey then gets a full-width illustrated card leading into its journal.

### The journeys

| # | Journey | Dates | Route | Photographs |
|---|---------|-------|-------|-------------|
| 001 | Barcelona to Madrid (Spain) | June 9–19, 2014 | Barcelona → Pamplona → Bilbao → San Sebastián → Burgos → Segovia → Madrid → Toledo | 84 |
| 002 | Madrid to Barcelona (Spain) | February 14–25, 2025 | Madrid → Seville → Valencia → Barcelona | 30 |
| 003 | The Coast by way of the Alps (France) | March 19–31, 2026 | Nice → Marseille → Montpellier → French Alps → Marseille → Nice → Monaco | 25 |
| 004 | Oslo to Lofoten (Norway) | August 19–25, 2026 | Oslo → Bodø → Hamnøy → Henningsvær | 25 |

Every route is confirmed and published, and every gallery is released. Monaco is a waypoint on the France route rather than a visited country: the 110m atlas carries no geometry small enough to shade it. The visited countries are the United States, Spain, France and Norway.

## Content model

Everything lives in `src/content/trips.ts`:

- **`countries`** — only countries the atlas can actually shade, listed in the order Sean first reached them. A country absent from the topology belongs on a route, not here. A country with `shadeBy: "states"` (only the United States) shades the states its places name instead of the whole country.
- **`trips`** — ordered newest first, which is the order the home page reads. Each record carries its own `number` (assigned by when the journey happened), headline, intro, closing note, anchor, accent, and links.
- **`route.published`** — the integrity gate. A pre-trip plan is *not* evidence of the route travelled, so a route stays unpublished until its actual stops are confirmed, and the globe draws nothing for it. `tripsForPublication` in `src/content/publication.mjs` strips an unpublished route's waypoints before the trip data is serialized for the browser, so draft coordinates never reach public HTML. All four routes are currently published.
- **`places`** — the United States places layer; see below.

`validateTravelData` in `src/scripts/globe-utils.mjs` runs at build time from `TravelGlobe.astro` and **throws**, so a broken record fails the build rather than shipping. It rejects duplicate slugs, unknown country codes, out-of-range coordinates, malformed route colours, a colour reused within one country, and a published route with fewer than two waypoints. For places it rejects duplicate ids, out-of-range coordinates, malformed dates, empty or misspelled states, and over-long notes.

## Journal pages

Each journey has two pages, both generated from one template over `getStaticPaths`:

- `src/pages/[trip]/index.astro` — the journal
- `src/pages/[trip]/photos.astro` — the contact sheet

`TripMap.astro` draws each journal's map **at build time** from the same world-atlas topology the globe uses, so a new trip gets its map from its waypoints with no hand-authored silhouette and no atlas shipped to the browser. The frame is fitted to the route rather than the country, because Spain's outline carries the Canaries and Norway's carries Svalbard, either of which would push the route into a corner; neighbouring land is drawn too so coastlines read correctly. Labels are pushed apart where stops crowd — Bilbao and San Sebastián, Nice and Monaco — with a leader line when one moves.

A journey without a preserved plan shows a **No itinerary** panel instead of the download door. Only Norway carries a document today.

## United States places

Most American travel was never a named journey, there are far more places than trips, and they arrive a few at a time, so the United States gets a lighter layer beside the journeys instead of journal pages. Built September 20, 2026; it holds 42 places across 25 states.

- **A place** (`PlaceRecord` in `src/content/trips.ts`) is an `id`, a `label`, a `state`, coordinates, an optional `date` at whatever precision is remembered (`2019`, `2019-07` or `2019-07-14`, rendered by `formatPlaceDate`), and an optional one-sentence `note`. There is no publication gate: a place is public once it is committed. `home: true` marks where Sean is from.
- **The state is the join key.** `state` is the full name exactly as `us-atlas` spells it (`properties.name`), which avoids an abbreviation-to-FIPS table. A misspelled state fails the build and names the offending place.
- **State fills.** `src/content/us-states.mjs` reads `us-atlas/states-10m.json` (already longitude/latitude) at build time, thins each visited state's outline to about 0.15° (invisible at the texture's 0.18° per pixel), and `TravelGlobe.astro` inlines only those rings in the existing globe payload; the browser never downloads the atlas. The globe paints the US plain, then the visited states in a softened orange. Shading by state also keeps Alaska and Hawaii from lighting up with the lower forty-eight.
- **Beam pins.** Each place is a one-pixel `THREE.LineSegments` beam (one geometry, one draw call for all of them) with a `THREE.Points` pick target at its tip. WebGL lines are always one pixel wide, which is what keeps dense pins readable without clustering. Hover or selection brightens the beam and shows a tooltip; the live region announces it. The home beam is red (`#ff2f45`) at full length. Beam colours go through `THREE.Color`, because sRGB values written straight into the vertex buffer render wrong.
- **Keyboard and no-WebGL path.** The US country card lists every place as a button, grouped by state.

## Photographs

Galleries are keyed by trip slug in `src/content/photos.ts`: Spain 2014 has 84 frames, Spain 2025 30, and France and Norway 25 each. Every photo carries authored alt text, a caption, and an optional location; dimensions come from the import. A gallery stays private until its slug is added to `publishedPhotoTripSlugs` in `src/content/publication.mjs`, which is also what makes it indexable and linked across the site; all four are released.

The contact sheet opens each frame in a `<dialog>` lightbox with previous/next buttons, the left and right arrow keys, and Escape to close.

Privacy is part of the pipeline. `scripts/prepare-photos.mjs` calls `.rotate()` and never `withMetadata()`, so EXIF — including GPS — is dropped from every derivative, and it resizes to fit 2400 px. Originals stay in a gitignored `incoming/` directory and never reach the repository. Public location labels are authored by hand and never derived from EXIF.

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
6. When the edit is complete, add the slug to `publishedPhotoTripSlugs` in `src/content/publication.mjs` to release the gallery.
7. Add an artwork branch for the new slug in `TripArtwork.astro`; without one the home card renders no illustration.
8. The journal, contact sheet, sitemap entry and globe marker all follow automatically. The Worker's edge sitemap index already points at Travel's generated sitemap, so `main` needs no change.

## Adding a place

Append one record to `places` in `src/content/trips.ts`:

```ts
{ id: "seattle", label: "Seattle", state: "Washington",
  latitude: 47.6062, longitude: -122.3321, date: "2019-07",
  note: "Optional single sentence." },
```

Four decimal places of coordinates are plenty. `state` must match the atlas spelling exactly, or the build fails. `date` and `note` can be added later. A state shades as soon as one place names it; nothing else needs changing.

## Tests

`npm test` runs 20 tests covering globe coordinates and antimeridian interpolation, the atlas texture seam, homeland shading, map label placement, data and place validation, state outline thinning, the publication gates, and the archived Norway plan (self-contained, no private planning details, a valid PDF). There are no automated browser tests yet.
