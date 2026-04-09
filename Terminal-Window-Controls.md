# Terminal Window Controls

The three traffic-light dots in the title bar of the terminal version (`version/c-terminal`) are functional window controls: **close**, **minimize**, **maximize**. All logic lives in `src/layouts/TerminalLayout.astro`.

## Behavior

| Button | State | Effect |
|---|---|---|
| Red (×) | `closed` | Hides the terminal window and shows a centered "process terminated" screen with a `$ ./relaunch` button. Enter or Escape also restores. |
| Yellow (−) | `minimized` | Hides the window and shows a small dock pill at `top-4 left-4` (mirrors where the title bar was). Clicking the pill restores. |
| Green (+) | `maximized` | Drops the body padding, `max-w-3xl` cap, rounded corners, and shadow — terminal fills the viewport edge to edge. Click again to restore. |

On hover or keyboard focus the dots reveal their hint glyphs (`×`, `−`, `+`), matching the macOS affordance.

## State machine

A single `data-window-state` attribute on `<html>` drives all layout via CSS selectors. Values: `normal`, `minimized`, `maximized`, `closed`.

- An inline head script applies the persisted state from `localStorage.terminalWindowState` before first paint, so there is no FOUC when a returning visitor lands on a minimized or closed window.
- `setupWindowControls()` runs on load and on `astro:after-swap` alongside `setupThemeToggle()`.
- A `prev` variable tracks whether you minimized from `normal` or `maximized`, so clicking the dock pill restores you to the right size.
- `closed` always restores to `normal` — relaunching the "process" is the simplest mental model.
- A global keydown listener handles Enter/Escape only while `closed`.

## Persistence

All four states persist across reloads via `localStorage.terminalWindowState`, independent of the existing `theme` key. This matches how the dark-mode toggle already behaves.

## Cross-feature interaction with Pretext

The Pretext-driven paragraph typewriter (see [[Pretext Terminal]]) uses a `resize` listener to re-compute line breaks when the container width changes. Maximize/restore transitions change `.terminal-window` width but do not fire a native `resize` event, so `setupWindowControls()` explicitly dispatches `new Event("resize")` inside `requestAnimationFrame` after every state change. Pretext then re-lays out every `[data-pretext]` paragraph at the new width.

## Accessibility

- Real `<button>` elements with `aria-label`s: `Close terminal`, `Minimize terminal`, `Maximize terminal`, `Restore terminal`.
- Focus moves to the relaunch button when closing, and back to the matching title-bar button when restoring, so keyboard users are not stranded.
- All transitions are wrapped in `@media (prefers-reduced-motion: no-preference)`.

## Scope

Terminal version only. Everything lives in `src/layouts/TerminalLayout.astro` — no new components, no changes to other branches.
