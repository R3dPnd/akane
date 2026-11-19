# Akane UI on pnd-lib-react, with a new "glass" theme

Date: 2026-11-19

## Why

Akane's dashboard (`runtime/ui`, i.e. the pnd-mcp `ui/` app) re-implements
pieces that already exist, or should exist, in `pnd-lib-react`: five copies of
`relTime`, a local `StatusBadge`, a local `CopyButton`, typing dots, spinners,
hand-rolled buttons and inputs in every panel. The goal is **less duplicate
code**, and a shared home for **generic AI text-conversation components**
(message bubbles, composer, "using a tool" and "working on it" indicators) that
any PND app can reuse.

At the same time Akane gets a new look: **sleek and modern, not arcade. No
pixel fonts.** The user picked the direction from mockups: "Glass", vivid
red → purple variant (palette below).

## Goals

1. `pnd-lib-react` supports **two themes**, chosen per app at runtime:
   - `arcade`: today's look (Silkscreen, neon, pixel frames, scanlines),
     unchanged. Kept as an option.
   - `glass`: the new look, and Akane's theme.
2. New generic chat components in the library (list below), with no
   Akane-specific wording or API calls in them.
3. Akane's UI uses library components wherever one fits, and generic
   components it needs are added to the library rather than kept locally.
4. Akane's UI drops Tailwind entirely; styling comes from the library plus a
   small Akane stylesheet that uses only library tokens.
5. Every Akane screen looks like the glass theme: chat, focus areas, modules,
   notes, metrics, system, the voice panel/widget, log panel, terminal
   indicator, focus mode.

## Non-goals

- No behaviour changes. Same tabs, same panels, same API calls, same store
  (`useDannStore`), same keyboard shortcuts. This is a re-skin and a refactor.
- Not preserving Dann of Thursday's look. Dann is retired; Akane is the only
  consumer of the runtime UI that matters. The old `rose` and default-blue
  palettes in `ui/src/theme.css` go away.
- Not migrating endless-illusion onto the library (it doesn't use it yet).
- No light mode.

## Anti-goals (failure even if it "works")

- Any pixel font, scanline or pixel frame visible in Akane.
- Akane wording ("checking your notes…", tool names, persona name) or Akane
  API knowledge baked into library components.
- The arcade theme visibly changing for an app that keeps using it.
- A half-migrated UI: some panels glass, some still Tailwind zinc/teal.

## The glass theme (as chosen)

- **Background:** radial gradient anchored top-left:
  `radial-gradient(110% 80% at 0% 0%, #5a0f24 0%, #2a0f3a 45%, #120a1f 100%)`,
  fixed to the viewport.
- **Surfaces:** frosted translucent panels: about `rgba(255,255,255,.07)` fill,
  `1px solid rgba(255,255,255,.10)` border, `backdrop-filter: blur(8–10px)`.
  Headers/bars use about `.04` fill. Radius 12–16px on panels and bubbles, fully
  round (999px) on pills, inputs and primary buttons in the composer.
- **Accent:** gradient `linear-gradient(135deg, #e11d48, #7c3aed)` on the
  user's own messages, the send button and primary buttons. Single-colour
  accent for focus rings, active tab and so on: crimson `#ff2d55` / violet `#8b2cf5`.
- **Tool chip:** tint `rgba(225,29,72,.16)`, text `#ffb3c4`.
- **Text:** ink about `#f3eef8`; muted about 50–60% opacity; placeholder `#b9a9c6`.
- **Type:** system sans: `-apple-system, "Inter", "Segoe UI", system-ui,
  sans-serif`. Monospace (`ui-monospace, SF Mono, Menlo`) only for code,
  logs and the terminal. No webfonts shipped for glass.
- **Status colours** (running / done / error / idle, log levels, pipeline
  stages) keep fixed meanings: green / amber / red / violet / zinc, tuned to
  sit on the dark plum background.
- In the library, `data-effects="reduced"|"off"` (its display prefs) turns
  off blur and glows for glass, like it turns off scanlines for arcade.
  *(Planner's call)* Akane does **not** adopt the library's display prefs
  (`useDisplay`, `DisplaySettings`, density, scale) in this work. That would be
  new behaviour. Akane's layout may still use `--gap`/`--pad` so it can adopt
  them later.

Reference mockup: `.superpowers/brainstorm/*/content/glass-v2.html` (the
"Vivid" card), gitignored but kept locally. It only shows chat; the builder
carries the same look over to the other screens.

## How it's built (decided)

### pnd-lib-react

- **Theme mechanism:** `data-theme="arcade" | "glass"` on `<html>`. Tokens
  that differ per theme (colours, fonts, radius, frame style, background) live
  under that selector. Components read tokens and never hard-code a theme.
  Default when unset: `arcade`, so existing usage is unchanged.
- Today's pixel-frame rule (box-shadow stepped borders on `.panel`, `.btn`,
  `.chip` …) becomes arcade-only; glass uses border + radius + blur.
- `styles.css` keeps working as the single import; it includes both themes.
- **New generic components** (names are suggestions; final API is the
  builder's):
  - `ChatMessage`: one message; `role: "user" | "assistant" | "system"`,
    content, optional time, optional `actions` slot (Akane puts its read-aloud
    button there; `CopyButton` fits there too).
  - `MessageList`: scrolling container that sticks to the bottom as messages
    arrive unless the user has scrolled up.
  - `Composer`: text input + send button; Enter sends, disabled state,
    placeholder, optional extra controls slot.
  - `ToolActivity`: pill with spinner and a caller-supplied label.
  - `WorkingIndicator`: label + spinner + live elapsed timer from a start
    timestamp (the "thinking deeply… 1m 12s" row).
  - `Spinner`, and the existing `TypingIndicator` restyled per theme.
  - Generic pieces Akane needs that aren't chat-specific, added as found
    during migration. Expected: `IconButton`, `Card`, a `Meter`/gauge (from
    SystemPanel's `GaugeCard`), a vertical icon `NavRail` (from `LeftNav`), a
    `Textarea` field if `TextField` doesn't already cover it.
  - Existing utilities replace Akane's local copies: `relTime`, `fmtTime`,
    `StatusBadge`, `CopyButton`, `Button`, `Tabs`, `TextInput`, `Select`,
    `Checkbox`, `Panel`, `EmptyState`, `Banner`, `useLoad`.
- Release as a new tag (e.g. `v0.2.0`); consumers pin the tag per the README.
  README gets a theme section and the new components in its table.
- Tests: extend `test/lib.test.ts` (vitest) for any new logic: elapsed-time
  formatting, stick-to-bottom decision, Enter-to-send.

### Akane runtime UI (pnd-mcp `ui/`)

- Add `pnd-lib-react` as a git dependency pinned to the new tag; import
  `pnd-lib-react/styles.css` before the app CSS.
- Remove Tailwind (`tailwind.config.ts`, `postcss.config.cjs`, Tailwind
  directives, every utility class). Replace with library components plus one
  app stylesheet for layout and Akane-only bits (voice orb, equalizer, trace
  bar), written against library tokens.
- `persona.theme` keeps flowing from `config.yaml` →
  `/api/v1/persona` → `document.documentElement.dataset.theme` (already wired in
  `useDannState.ts`). Valid values become `glass` and `arcade`; empty means
  `glass`. Delete `ui/src/theme.css`.
- *(Planner's call)* Akane's own CSS (orbs, equalizer, trace bar, xterm and
  recharts colours, layout) targets **glass only**. Under `arcade`, Akane
  should render without breaking (library components pick up arcade), but its
  own pieces aren't designed or visually checked for arcade.
- Build from pnd-mcp's `persona-agnostic` branch, which the akane submodule
  tracks (not `main`).
- Akane-specific stays in Akane: the `TOOL_ACTIVITY` wording map, the voice
  `StateOrb`/`MiniOrb`, `TraceBar`, xterm `TerminalPane` (its xterm colour
  theme is updated to match glass), recharts in `MetricsPage` (colours from
  tokens).
- This is pnd-mcp work: commit in pnd-mcp, then bump the submodule here.
  Per CLAUDE.md, don't edit `runtime/` from the akane repo directly.

### Akane persona repo

- `config.yaml`: `persona.theme: glass` (comment updated).
- Submodule bump to the pnd-mcp commit with the new UI.

## Order

1. Library: theme split (arcade unchanged) and glass tokens/styles.
2. Library: new chat components and other generic components.
3. Tag the library release.
4. pnd-mcp UI: add dependency, migrate panel by panel, remove Tailwind last.
5. Akane: config change and submodule bump; check with `akane dev --voice`.

## Verification

- Library: `npm run typecheck`, `npm test`, `npm run build` pass.
- pnd-mcp UI: `npm run build` (tsc + vite) passes; no `className` contains a
  Tailwind utility; `tailwindcss` is gone from `package.json`.
- Visual: run `akane dev` and screenshot every tab plus the voice widget, log
  panel, terminal indicator and focus mode. Compare against the Vivid mockup.
  Nothing is pixel-font; nothing regressed functionally (send a chat, see tool
  chip and working indicator, toggle voice, read aloud).
- Arcade: a test page or story rendering library components under
  `data-theme="arcade"` looks as before (side-by-side screenshot with v0.1.0).
  Akane itself is only checked under glass.
- Akane launcher tests still pass (`.venv/bin/pytest tests --cov=launcher`).

## Left to the builder

- Exact component APIs, file layout inside the library, and CSS
  organisation (one file per theme vs one file with theme blocks).
- Exact shades within the stated palette, spacing, and hover/focus states.
- How to develop the library against the UI locally before tagging
  (`npm link`, a temporary `file:` dependency, etc.), as long as the
  committed pnd-mcp `package.json` pins a git tag.
- Whether `DisplaySettings`' `pixel | readable` font option is hidden under
  glass (it should not offer a pixel font there).
- Splitting work into commits/PRs.
