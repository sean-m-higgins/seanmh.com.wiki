# Blueprint

Version F (`version/f-blueprint`) is the public systems case study for seanmh.com. It explains the portfolio as a living 2D architecture map: experiences, edge routing, shared content, optional services, independent delivery, and progressive-enhancement guarantees.

## Public contract

- Canonical URL: `https://seanmh.com/systems/`
- Pages origin: `https://seanmh-blueprint.pages.dev`
- Branch: `version/f-blueprint`
- Version identity/header: `f-blueprint`
- Routing: `/systems/*` is resolved before `?v=` or `pv`; the public prefix is stripped at the origin boundary
- Discovery: linked from the Nexus and included in the Worker-owned sitemap
- Indexing: the apex path is indexable and self-canonical; the direct Pages origin returns `noindex`

Blueprint is deliberately absent from the universe dial's **pills** and from the Worker's preference-selected `ROUTABLE` collection: it is a path namespace, not a selectable version, and visiting it does not modify the visitor's selected portfolio version.

It does, however, **render** the dial, so a visitor can leave for Scroll, Card or Terminal without doubling back through the portfolio. The copy is ported into Blueprint's own CSS rather than shared byte-for-byte — see [[Version Switcher]].

## Experience

The page opens with a concise system thesis and repository-verified summary. Its main canvas connects selectable nodes across five regions:

1. Experience — Scroll, Card, Terminal, Nexus, Halfpipe, Counter, and Blueprint
2. Edge — public origin, Worker boundary, and resolution precedence
3. Content — canonical facts and the shared-file contract
4. Service — the optional assistant, leaderboards, and KV boundary
5. Delivery — branches, Pages projects, checks, and fallbacks

“Follow one request” runs a seven-stop guided journey through those systems. Afterward the map remains freely explorable. Selecting a node opens a concise decision/evidence panel and deep-links to its server-rendered detail record.

## Progressive enhancement

- The complete five-layer architecture index is static HTML and remains available without JavaScript.
- JavaScript adds only the node dialog, flow highlighting, keyboard tour controls, and guided narration.
- Small screens receive a deliberate vertical request path rather than a scaled-down spatial canvas.
- Reduced motion disables pulsing, animated flow dashes, smooth scrolling, and transition movement.
- No WebGL, analytics, accounts, live telemetry, API request, or third-party font is required.

## Local development

Build and preview the branch on port 4327, then use the main worktree's dev proxy and open `http://localhost:8787/systems/`. The proxy mirrors production path stripping, cookie isolation, redirect rewriting, and public cache behavior.
