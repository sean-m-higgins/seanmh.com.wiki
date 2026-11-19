# Casa Higgins — Version H

Casa Higgins is a seven-room house for Sean's software, woodworking, art, and Eagle Scout ramp project, inspired by Antoni Gaudí and the procedural storytelling documented in the repository's `.inspiration` survey of Kengo Works. It is an alternate portfolio presentation, selected with `/?v=h-gaudi`, with the same preference-cookie contract as Scroll, Card, and Terminal. Scroll remains the default.

**Status:** live since September 21, 2026. Cloudflare Pages project: `seanmh-gaudi`. Public route: `https://seanmh.com/?v=h-gaudi`. Worktree: `wt/h-gaudi`. Local preview port: `4329`.

## Experience

Threshold introduces a limestone portal. Structure is a horizontally scrollable sketchbook with five interactive studies: gravity, branching, ruled geometry, light, and trencadís. Works retains four software exhibits. Growth shows four supplied woodworking photographs, ordered and captioned from freshman through senior. Courtyard places seven simple canvas frames around Sunny, ready for future artwork. Eagle gives the portable wheelchair ramp its own room, with a reference-informed, not-to-scale drawing of its long metal deck, wheeled base, right-aligned square landing, and open left side. Light closes with a customizable, reproducible mosaic and contact links. One measured inlay connects all seven rooms. Three rooms link to their [[Films]] film: Growth to `grain`, Courtyard to `gesso` and Eagle to `ramp`, each with a looping square preview (`FilmPreview.astro`, loops copied into `public/film-previews/`, loaded with `preload="none"`) and a "Watch the full film" link to `/films/<slug>/`. This edition no longer repeats the career timeline or biography. The ending is “Make something worth keeping.”

The site keeps meaningful text and controls in HTML. Original build-time SVG illustrates stone, ceramic, structure, and nature. A lazy Three.js light volume enhances the opening on desktop hover/fine-pointer devices above 900px; touch/small screens use a lightweight light drift. The entire architectural drawing remains visible if JavaScript or WebGL is unavailable. Native scrolling, disclosures, keyboard controls, and reduced-motion support are part of the base experience.

## Development

Use the H branch's `.nvmrc` (Node 22.23.2; minimum 22.19). Run `npm ci`, `npm run check`, `npm test`, `npm run build`, and `npm run preview -- --port 4329`. The main worktree's `scripts/dev-proxy.mjs` maps `h-gaudi` to port 4329. Use the proxy for version-cookie and same-origin integration checks.

The new edition reuses canonical `site.ts` and `projects.ts`; shared experience and portrait files remain synchronized but are not displayed in H. Its edition-specific `src/content/making.ts` holds the four woodworking projects, seven artwork slots, and the future Eagle photo slot. Supplied woodworking originals remain gitignored; stripped, responsive WebP/AVIF derivatives are published. The Eagle reference photo also remains local and unpublished. See `docs/photographs.md` for the workflow. H joins the six-branch shared-file check.

Casa Higgins is absent from the shared version-switcher choices. The Nexus orb is its sole public discovery point, and H's upper-right “Nexus” button provides the reciprocal route. The synchronized switcher file is retained only for the shared-file contract. Nexus has an architectural H miniature, and Blueprint records nine experiences.

## Mosaic permalink and export

There are six patterns, six glaze palettes, and three outer forms: 108 combinations plus seeded variations. `/?v=h-gaudi&seed=42&motif=spiral&glaze=rose&form=arch#light` selects one reproducible piece. Seeds are unsigned 32-bit decimal integers; invalid input uses `190826`. Named choices are allowlisted. Seed-only links retain the original edition's tile points and colors. Reroll always changes the pattern, preserves unrelated query parameters, and explicitly selects `v=h-gaudi`. PNG export snapshots the chosen SVG and metadata before asynchronous work; its 1200×1400 image includes title, glaze, form, seed, and site credit. No server, login, storage, or external AI request is involved.

## Visual record and checks

The branch's `docs/design.md` documents references, material tokens, typography, geometry, interaction, and original asset provenance. `docs/verification.md` records measured checks and limitations. The checkpoint passes Astro validation, 13 unit tests, and its production build. Chromium and WebKit pass the collection navigation, Nexus-return, ramp, overflow, and automated WCAG A/AA checks at 360, 540, 768, and 1440px. Firefox remains unverified on the current host because Playwright could not create its profile. `scripts/studies.mjs` captures comparative compositions; `scripts/visual-qa.mjs --all` runs the broader browser suite; `scripts/capture.mjs` creates the social image and walkthrough. Screenshots and recordings live in gitignored `artifacts/`.

## Deployment record and rollback

The Git-connected `seanmh-gaudi` Pages project watches `version/h-gaudi`, runs `npm run build`, and publishes `dist`. The origin returned 200 before the public route was enabled. Wrangler deployed Worker version `035922bc-9196-4180-ae65-3c9e0c9ec1db` on September 21, 2026. A live request to `/?v=h-gaudi&seed=42` returned 200 with `X-Portfolio-Version: h-gaudi` and the correct cookie; an anonymous `/` request still returned `a-scroll`. Nexus contains the H portal and the shared switcher deliberately does not.

If H becomes unhealthy, roll the Worker back to its prior version or remove the H routing entry while retaining the independently deployed origin and branch for diagnosis. No database migration is involved.
