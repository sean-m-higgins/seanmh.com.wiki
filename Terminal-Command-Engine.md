# Terminal Command Engine

`version/c-terminal` is now an interactive terminal after the boot sequence finishes. The first few blocks still type out as a scripted intro, but the final prompt is a real `<input>`-backed command line with history, tab completion, and command output rendered into the terminal session.

## Files

| File | Role |
|---|---|
| `src/pages/index.astro` | Boot sequence, embedded terminal data payload, command registry, prompt behavior, secret-gated `ask` flow, local `ask` fallback, `/api/ask` streaming client |
| `src/pages/api/ask.ts` | On-demand Astro/Cloudflare route: secret-gated Claude Sonnet 5 call, streams the Anthropic SSE response back. **Note:** shadowed by the front `worker.js` at `seanmh.com` — see [[Cloudflare Worker]]. |
| `src/components/TerminalBlock.astro` | Reusable boot-sequence command/output block |
| `src/content/projects.ts` | Shared project metadata used by `ls projects`, `cat projects/<id>`, `open <project>`, `cat resume.md`, and `ask` context |
| `src/content/experience.ts` | Work/education source of truth |
| `src/content/site.ts` | Contact/social source of truth |
| `scripts/write-git-log.mjs` | Generates a small `src/content/git-log.ts` file before dev/build |

## Boot Sequence vs. Live Prompt

1. Astro renders the boot commands (`whoami`, `cat about.txt`, `ls experience/`, `ls projects/`, `ls education/`, `contact`).
2. The inline script waits for fonts, runs Pretext layout for `[data-pretext]` paragraphs, and types the boot commands/output in order.
3. When the intro finishes, `#terminal-prompt` becomes visible/enabled and focus moves to the input.
4. New commands append blocks into `#terminal-live-region` without re-rendering the page.

The prompt is a real form/input instead of `contenteditable`, which keeps mobile keyboard behavior and accessibility predictable.

## Commands

| Command | Behavior |
|---|---|
| `help` | Lists supported commands and notes that `ask` is private (secret-gated). |
| `ls` | Shows top-level pseudo-files/directories. |
| `ls projects/` | Lists project IDs from `src/content/projects.ts`. |
| `ls experience/` | Lists work-entry IDs derived from `src/content/experience.ts`. |
| `ls education/` | Lists education-entry IDs derived from `src/content/experience.ts`. |
| `cat about.txt` | Prints the about copy embedded in the terminal page. |
| `cat resume.md` | Generates a resume-like Markdown view from site, experience, projects, and education content. |
| `cat contact.txt` | Prints email, GitHub, and LinkedIn. |
| `cat projects/<id>` | Prints title, summary, source, and URL for one project. |
| `cat experience/<id>` | Prints one work entry. |
| `cat education/<id>` | Prints one education entry. |
| `open <project>` | Opens the project URL in a new tab. |
| `open github` / `open linkedin` / `open email` | Opens the configured contact target. |
| `git log` | Prints the generated commit history from `src/content/git-log.ts`. |
| `switch <a-scroll\|b-card\|c-terminal>` | Navigates to `/?v=<version>` so the Worker routes to that version and Phase 1 transitions can run. Aliases: `scroll`, `card`, `terminal`. |
| `ask <question>` | Prompts for a shared access secret (masked, held per-tab), then calls `/api/ask` for a streamed, grounded answer; falls back to a local content search if the API is unavailable. |
| `clear` | Clears the entire terminal screen — live command output **and** the static boot blocks. |
| `whoami`, `contact`, `pwd`, `date`, `history` | Utility commands. |

Unknown commands get a friendly `command not found` message and point users back to `help`.

## History and Completion

- Up/down arrows walk through commands entered in the current page session.
- Tab completes command names and known arguments for `ls`, `cat`, `open`, and `switch`.
- Clicking the terminal body refocuses the prompt unless the click target is an interactive element (`a`, `button`, `input`, etc.).

## `git log` Generation

`git log` is intentionally baked at build/dev time rather than exposing the repository to the client.

- `scripts/write-git-log.mjs` runs on `predev` and `prebuild`.
- It writes the latest 20 one-line commits to `src/content/git-log.ts`.
- `src/content/git-log.ts` is gitignored because it is a generated build artifact. Do not commit it.
- If Git history is unavailable during a build, the script writes a small fallback entry instead of failing the build.

## `ask <question>` Flow

`ask` is gated behind a shared secret so the paid AI endpoint is not open to the public.

1. On `ask <question>`, the client checks the question length (≤ 500 chars) and whether a secret is already held for the tab.
2. If no secret is held, the input switches to a **masked prompt** for the access secret. The secret is never echoed into the terminal, never written to command history, and is stored in `sessionStorage` for the tab. `Esc` cancels.
3. The client builds a grounding context from the same site/experience/project/git-log content used by other commands and `POST`s `{ question, context, secret }` to `/api/ask`.
4. The endpoint verifies the secret (constant-time), enforces caps, and calls Anthropic with streaming enabled.
5. The client parses Anthropic SSE events and appends text deltas into the terminal output.
6. On `401` the client clears the stored secret and asks the visitor to retry. On a network/other failure it prints a **local fallback** answer derived from baked-in content (free, no tokens).

The local fallback keeps the terminal useful in local development and if the API is unreachable. Because the résumé content is already fully public via `cat`/`git log`, the secret protects **token spend**, not information — rotate the secret to revoke access.

### Which endpoint actually serves `/api/ask`?

There are two implementations of the same contract (`{question, context, secret}` in, Anthropic SSE out, `401` on a bad secret):

- **`worker.js` on `main`** (front router) owns `/api/*` before proxying to the per-version Pages origins, so **at `seanmh.com` this is the handler that runs.** It is secret-gated Claude Sonnet 5 with KV rate limiting. A commit on `main` alone does not change production: the Worker goes live only when `npx wrangler deploy` is run from the `main` checkout, after `npx wrangler deploy --dry-run` passes (see [[Cloudflare Worker]]).
- **`src/pages/api/ask.ts`** (this branch) is the near-identical Astro route. It runs when the c-terminal origin is hit directly (e.g. `seanmh-terminal.pages.dev/api/ask`) and is what `astro dev` serves locally (via `.dev.vars`); at `seanmh.com` it is shadowed by the front worker.

Keep the two in sync when changing the contract. See [[Cloudflare Worker]] for the worker-side guardrails and required bindings.

## Cross-Feature Notes

- The engine is initialized on load and on `astro:after-swap`, matching the rest of the terminal layout initialization pattern.
- A cleanup function removes old listeners/timers before reinitializing to avoid duplicate handlers after swaps.
- `prefers-reduced-motion: reduce` skips the typewriter delays and enables the prompt immediately.
- The terminal content wrapper carries `vt-skip-intro` so arrivals from the version switcher do not replay the full boot during a cross-document View Transition.
