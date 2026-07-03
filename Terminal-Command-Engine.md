# Terminal Command Engine

`version/c-terminal` is now an interactive terminal after the boot sequence finishes. The first few blocks still type out as a scripted intro, but the final prompt is a real `<input>`-backed command line with history, tab completion, and command output rendered into the terminal session.

## Files

| File | Role |
|---|---|
| `src/pages/index.astro` | Boot sequence, embedded terminal data payload, command registry, prompt behavior, local `ask` fallback, `/api/ask` streaming client |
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
| `help` | Lists supported commands and hints at the planned hidden bridge command for the next phase. |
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
| `ask <question>` | Calls `/api/ask` for a streamed, grounded answer, then falls back to a local content search if the API is unavailable. |
| `clear` | Clears live command output. |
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

The terminal tries the real API first:

1. Client builds a grounding context from the same site/experience/project/git-log content used by other commands.
2. Client `POST`s `{ question, context }` to `/api/ask`.
3. The Worker calls Anthropic with streaming enabled.
4. The client parses Anthropic SSE events and appends text deltas into the terminal output.
5. If the API route is unavailable, unconfigured, rate-limited, or interrupted before text arrives, the client prints a local fallback answer derived from baked-in content.

This fallback is deliberate: the terminal stays useful in local development and before Cloudflare secrets/KV are provisioned.

See [[Cloudflare Worker]] for the Worker-side `/api/ask` route, secrets, and rate limiting.

## Cross-Feature Notes

- The engine is initialized on load and on `astro:after-swap`, matching the rest of the terminal layout initialization pattern.
- A cleanup function removes old listeners/timers before reinitializing to avoid duplicate handlers after swaps.
- `prefers-reduced-motion: reduce` skips the typewriter delays and enables the prompt immediately.
- The terminal content wrapper carries `vt-skip-intro` so arrivals from the version switcher do not replay the full boot during a cross-document View Transition.
