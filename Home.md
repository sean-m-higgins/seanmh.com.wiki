# seanmh.com Wiki

seanmh.com is a multi-version portfolio site. Three visual versions of the same portfolio are served from the same domain, with visitors randomly assigned a version on first visit. A Cloudflare Worker handles routing, and each version is deployed independently via Cloudflare Pages. Three further standalone versions live outside the rotation, reachable only by explicit `?v=`: [[Nexus]], a 3D portal entry world, the [[Halfpipe Game]], an arcade snowboard game (both live), and the [[Counter Game]], a 2D boxing game (Worker routing deployed; its Pages project is not yet created).

```
Visitor → seanmh.com (Cloudflare DNS)
       → Cloudflare Worker (picks version, sets cookie)
       → Proxies to one of:
           ├── seanmh-scroll.pages.dev   (version/a-scroll)
           ├── seanmh-card.pages.dev     (version/b-card)
           └── seanmh-terminal.pages.dev (version/c-terminal)
```

## Pages

- [[Architecture]] — Services, DNS, infrastructure overview
- [[Branching Strategy]] — Branch layout, content contract, syncing content across versions
- [[Cloudflare Worker]] — Version routing logic, cookies, weights, manual override, and `/api/ask`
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
- [[Nexus]] — 3D portal entry world (three.js) on `version/nexus`; each other version is a portal, not yet wired into rotation
- [[Halfpipe Game]] — arcade snowboard halfpipe game (three.js) on `version/d-3d-game`; global KV leaderboard via `/api/score`; manual-only like Nexus
- [[Counter Game]] — 2D boxing score-attack game (Canvas 2D, no three.js) on `version/e-2d-game`; separate KV leaderboard via `/api/score/boxing`; manual-only; **Pages project still pending**
