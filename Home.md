# seanmh.com Wiki

seanmh.com is a multi-version portfolio site. Four portfolio versions are served from the same domain. **`a-scroll` is the canonical version** — everyone who arrives without a preference gets it — and the other three are reached by an explicit `?v=`: [[Card|Card Background]] and the [[Terminal|Terminal Command Engine]] through the in-page [[Version Switcher]], and [[Casa Higgins|Gaudi]] (Version H) through the [[Nexus]]. A Cloudflare Worker handles routing, and each version is deployed independently via Cloudflare Pages. Three standalone experiments are never served by default: [[Nexus]], the [[Halfpipe Game]], and the [[Counter Game]]. [[Blueprint]] is Version F, a public systems case study with its own stable `/systems/` path, [[Travel]] is Version G, a travel archive at `/travel/`, and [[Films]] is Version I, a collection of short films at `/films/`.

```
Visitor → seanmh.com (Cloudflare DNS)
       → Cloudflare Worker
       → /systems/* → seanmh-blueprint.pages.dev (path-owned; no version cookie)
       → /travel/*  → seanmh-travel.pages.dev    (path-owned; no version cookie)
       → /films/*   → seanmh-films.pages.dev     (path-owned; no version cookie)
       → everything else → resolves version and session preference
       → Proxies to one of:
           ├── seanmh-scroll.pages.dev   (version/a-scroll)  ← default
           ├── seanmh-card.pages.dev     (version/b-card)
           ├── seanmh-terminal.pages.dev (version/c-terminal)
           └── seanmh-gaudi.pages.dev    (version/h-gaudi)
```

## Pages

- [[Gaudi]] — Casa Higgins, a live seven-room architectural portrait on `version/h-gaudi`, discovered through the Nexus

- [[Architecture]] — Services, DNS, infrastructure overview
- [[Branching Strategy]] — Branch layout, content contract, syncing content across versions
- [[Cloudflare Worker]] — Version routing logic, cookies, the canonical default, manual override, and `/api/ask`
- [[Cloudflare Pages]] — Pages project setup and auto-deploy config
- [[Version Switcher]] — The in-page UI for switching between versions
- [[Scroll Experience]] — GSAP/Lenis scroll scenes, expanded About, handwritten quote notes, and Sunny cameos on `version/a-scroll`
- [[Intro Loader]] — Boxing sparring intro/loader that wipes away on first paint (`version/a-scroll`)
- [[Hero Constellation]] — Particle-network hero background that links to the cursor and fades on scroll (`version/a-scroll`)
- [[Card Background]] — Interactive three.js Chladni-particle + topographic background on `version/b-card`
- [[Development]] — Local dev setup, tech stack, adding new versions
- [[Pretext Terminal]] — Pretext.js-driven line-by-line boot-sequence output reveal on `version/c-terminal`
- [[Terminal Command Engine]] — Interactive prompt, command registry, history, completion, generated `git log`, and `ask`
- [[Terminal Window Controls]] — Functional close / minimize / maximize buttons on `version/c-terminal`
- [[Nexus]] — 3D portal entry world (three.js) on `version/nexus`; each other version is a portal, reachable only by explicit `?v=`
- [[Halfpipe Game]] — arcade snowboard halfpipe game (three.js) on `version/d-3d-game`; global KV leaderboard via `/api/score`; manual-only like Nexus
- [[Counter Game]] — 2D boxing score-attack game (Canvas 2D and a small WebGL2 print shader, no three.js) on `version/e-2d-game`; separate KV leaderboard via `/api/score/boxing`; manual-only like Nexus
- [[Blueprint]] — accessible living architecture map on `version/f-blueprint`; public at `/systems/` and linked from Nexus
- [[Travel]] — interactive globe and travel journals on `version/g-travel`; public at `/travel/` and linked from Nexus
- [[Films]] — *from life*, five short films made in code from Sean's own photos and videos on `version/i-films`; public at `/films/` and linked from Nexus, Casa Higgins and Scroll
