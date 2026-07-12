# seanmh.com Wiki

seanmh.com is a multi-version portfolio site. Three visual versions of the same portfolio are served from the same domain, with visitors randomly assigned a version on first visit. A Cloudflare Worker handles routing, and each version is deployed independently via Cloudflare Pages.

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
- [[Scroll Experience]] — GSAP/Lenis scroll-driven scenes (pinned hero, reveals, timeline draw) on `version/a-scroll`
- [[Card Background]] — Interactive three.js Chladni-particle + topographic background on `version/b-card`
- [[Development]] — Local dev setup, tech stack, adding new versions
- [[Pretext Terminal]] — Pretext.js-driven line-by-line boot-sequence output reveal on `version/c-terminal`
- [[Terminal Command Engine]] — Interactive prompt, command registry, history, completion, generated `git log`, and `ask`
- [[Terminal Window Controls]] — Functional close / minimize / maximize buttons on `version/c-terminal`
