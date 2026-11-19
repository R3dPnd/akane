# Akane UI on pnd-lib-react (glass theme) Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Give pnd-lib-react a second theme ("glass", red→purple) and generic chat components, then rebuild Akane's dashboard on the library with no Tailwind.

**Architecture:** The library keeps today's arcade CSS untouched as the default and adds `glass.css`, an override layer whose every rule is scoped to `:root[data-theme="glass"]`. New components get arcade base styles in `components.css` plus glass overrides. Akane's UI (pnd-mcp `ui/`) imports the library, sets `data-theme` from `persona.theme` (default `glass`) and migrates panel by panel; Tailwind is removed last.

**Tech Stack:** React 18, TypeScript 5, plain CSS custom properties, vitest (library), Vite 6 + Electron (Akane UI), recharts, xterm.

**Spec:** `docs/superpowers/specs/2026-11-19-akane-ui-library-design.md` (akane repo). Read it before starting.

## Repos and branches

| Repo | Path | Branch |
|------|------|--------|
| pnd-lib-react | `/Users/prestonharms/Git/r3dpnd/pnd-lib-react` | new `glass-theme` from `main` |
| pnd-mcp | `/Users/prestonharms/Git/r3dpnd/pnd-mcp` (the clone, **not** `akane/runtime`) | new `glass-ui` from `persona-agnostic` |
| akane | `/Users/prestonharms/Git/r3dpnd/akane` | new `glass-ui` from `main` |

Paths in tasks 1–5 are relative to pnd-lib-react, 6–12 to `pnd-mcp/ui/`, 13–14 to akane.

## Global Constraints

- No pixel font, scanline or pixel frame visible in Akane under glass.
- Glass palette (from the spec): background `radial-gradient(110% 80% at 0% 0%, #5a0f24 0%, #2a0f3a 45%, #120a1f 100%)` fixed; surfaces `rgba(255,255,255,.07)` fill, `1px solid rgba(255,255,255,.10)` border, `backdrop-filter: blur(8–10px)`; bars `.04` fill; radius 12–16px panels/bubbles, 999px pills/composer; accent gradient `linear-gradient(135deg, #e11d48, #7c3aed)`; solid accents `#ff2d55` / `#8b2cf5`; tool chip `rgba(225,29,72,.16)` on `#ffb3c4`; ink `#f3eef8`; placeholder `#b9a9c6`.
- Glass type: `-apple-system, "Inter", "Segoe UI", system-ui, sans-serif`; mono `ui-monospace, "SF Mono", Menlo, monospace` only for code, logs, terminal. No webfonts shipped for glass.
- Status colours keep fixed meanings across themes (green done, amber stopped/warn, red error, violet thinking, muted idle).
- `data-effects="reduced"|"off"` removes blur and glows under glass.
- Arcade must look exactly as v0.1.0: do **not** edit existing rules in `src/styles/theme.css` or `src/styles/components.css`; only append new sections.
- Library components contain no Akane wording, tool names, persona names or API calls.
- No behaviour changes in Akane: same tabs, panels, API calls, store, shortcuts.
- Never edit `akane/runtime/` directly; pnd-mcp work happens in the pnd-mcp clone, then the akane submodule is bumped.
- Pushing branches/tags is outward-facing: ask the user before any `git push`.
- Commit messages end with `Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>`.

## Review Focus

1. **IME input:** pressing Enter to confirm a Japanese/IME composition must not send the message. Test: Task 2 `isSendKey` with `isComposing: true`.
2. **Reading history while new messages arrive:** if the user has scrolled up, a server-posted message (morning report, finished hunt) must not yank them to the bottom; their own sent message always scrolls to the bottom. Test: Task 2 `isNearBottom`; wiring checked in Task 7 step 4.
3. **Long content in bubbles:** multi-line replies keep their newlines; long unbroken URLs/paths wrap instead of widening the bubble or the page. Check: Task 3 CSS (`white-space: pre-wrap; overflow-wrap: anywhere`), Task 7 step 4.
4. **Clock skew / reload on background work:** a `pending_job.started` slightly in the future (server vs client clock) shows `0s`, never a negative time. Test: Task 2 `fmtElapsed`.
5. **Old or unknown theme names:** a persona config still saying `theme: rose` (or empty) renders glass, not an unstyled page. Test: Task 1 `resolveTheme`.

---

## Part A: pnd-lib-react

### Task 1: Theme switch and glass base

**Files:**
- Create: `src/theme.ts`, `src/styles/glass.css`
- Modify: `src/styles/styles.css` (add `@import "./glass.css";` after components), `src/index.ts`, `src/components/DisplaySettings.tsx`, `scripts/build.mjs` (only if it doesn't already copy every file in `src/styles`; it copies the folder, so likely no change)
- Test: `test/lib.test.ts`

**Interfaces:**
- Produces: `type Theme = "arcade" | "glass"`; `THEMES: readonly Theme[]`; `resolveTheme(value: string | null | undefined, fallback?: Theme): Theme` (fallback defaults to `"arcade"`); `applyTheme(theme: Theme): void` (sets `document.documentElement.dataset.theme`). `DisplaySettings` gains prop `showFont?: boolean` (default `true`; hides the Pixel/Readable control when false).

- [ ] **Step 1: Write the failing test**

```ts
describe("resolveTheme", () => {
  it("accepts known themes", () => {
    expect(resolveTheme("glass")).toBe("glass");
    expect(resolveTheme("arcade", "glass")).toBe("arcade");
  });
  it("falls back for empty, unknown and legacy names", () => {
    expect(resolveTheme(undefined)).toBe("arcade");
    expect(resolveTheme("", "glass")).toBe("glass");
    expect(resolveTheme("rose", "glass")).toBe("glass");
    expect(resolveTheme(" Glass ")).toBe("glass"); // trimmed, case-insensitive
  });
});
```

- [ ] **Step 2: Run** `npm test`. Expected: FAIL, `resolveTheme` not exported.
- [ ] **Step 3: Implement `src/theme.ts`** and export it from `src/index.ts` under a `// Themes` heading.
- [ ] **Step 4: Run** `npm test`. Expected: PASS.
- [ ] **Step 5: Write `src/styles/glass.css`.** Every selector starts with `:root[data-theme="glass"]`. It must:
  - Redefine tokens: `--bg`, `--panel`, `--panel-2`, `--well`, `--line`, `--line-hover`, `--ink`, `--muted`, `--placeholder`, `--accent: #ff2d55`, `--focus: #8b2cf5`, `--body-font` (glass sans), and the status palette tuned for the plum background. Add new tokens used by later tasks: `--surface: rgba(255,255,255,.07)`, `--surface-bar: rgba(255,255,255,.04)`, `--surface-line: rgba(255,255,255,.10)`, `--blur: 10px`, `--radius: 14px`, `--radius-sm: 8px`, `--accent-2: #8b2cf5`, `--accent-grad: linear-gradient(135deg, #e11d48, #7c3aed)`, `--tool-bg: rgba(225,29,72,.16)`, `--tool-ink: #ffb3c4`. Also define `--pixel` as the glass sans so any stray `font-family: var(--pixel)` renders sans.
  - Set `body` background to the spec gradient (fixed), no scanlines.
  - Override every pixel-framed selector from theme.css (`.pixel-frame, .panel, .btn, .field textarea, .avatar, .banner, .status, .tag, .chip, .tab, .control input, .control select`, `.seg__opt`, `.btn--primary` and its states): `box-shadow: none`, `border: 1px solid var(--surface-line)`, radius tokens, no `text-transform: uppercase`/letter-spacing, no text-shadow; `.panel` gets `background: var(--surface)` + `backdrop-filter: blur(var(--blur))`; `.panel h2` sans, sentence case, no `▶`; `.btn--primary` uses `--accent-grad`, white text, radius 999px; `.btn:active` no translate; `.empty--center::after` no blinking cursor; `.typing__dots i` round dots.
  - `:root[data-theme="glass"][data-effects="reduced"]` and `[data-effects="off"]`: `--blur: 0px`, no box-shadow glows; `off` also flattens the background to `#120a1f`.
  - `@supports not (backdrop-filter: blur(1px))`: surfaces fall back to an opaque `#1d1027`.
- [ ] **Step 6: In `DisplaySettings`** wrap the font control in `{showFont && …}`.
- [ ] **Step 7: Verify arcade untouched.** Run `git diff main -- src/styles/theme.css src/styles/components.css`. Expected: empty. Run `npm run typecheck && npm run build`. Expected: both pass; `dist/glass.css` exists.
- [ ] **Step 8: Commit** `feat: add glass theme and theme switch`.

### Task 2: Chat logic helpers

**Files:**
- Create: `src/chat.ts`
- Modify: `src/index.ts`
- Test: `test/lib.test.ts`

**Interfaces:**
- Produces:
  - `fmtElapsed(fromMs: number, nowMs: number): string`: `"Ns"` under a minute, else `"Mm SSs"` (seconds zero-padded); negative clamps to `"0s"`.
  - `isNearBottom(m: { scrollTop: number; scrollHeight: number; clientHeight: number }, threshold?: number): boolean` (default threshold 48 px).
  - `isSendKey(e: { key: string; shiftKey: boolean; isComposing?: boolean }): boolean`: true only for Enter without Shift and not composing.

- [ ] **Step 1: Write the failing tests**

```ts
describe("chat helpers", () => {
  it("formats elapsed time", () => {
    expect(fmtElapsed(0, 0)).toBe("0s");
    expect(fmtElapsed(0, 59_900)).toBe("59s");
    expect(fmtElapsed(0, 72_000)).toBe("1m 12s");
    expect(fmtElapsed(0, 65_000)).toBe("1m 05s");
    expect(fmtElapsed(10_000, 5_000)).toBe("0s"); // started "in the future"
  });
  it("knows when the list is at the bottom", () => {
    expect(isNearBottom({ scrollTop: 552, scrollHeight: 1000, clientHeight: 400 })).toBe(true);
    expect(isNearBottom({ scrollTop: 300, scrollHeight: 1000, clientHeight: 400 })).toBe(false);
    expect(isNearBottom({ scrollTop: 0, scrollHeight: 300, clientHeight: 400 })).toBe(true);
  });
  it("sends on Enter only", () => {
    expect(isSendKey({ key: "Enter", shiftKey: false })).toBe(true);
    expect(isSendKey({ key: "Enter", shiftKey: true })).toBe(false);
    expect(isSendKey({ key: "Enter", shiftKey: false, isComposing: true })).toBe(false);
    expect(isSendKey({ key: "a", shiftKey: false })).toBe(false);
  });
});
```

- [ ] **Step 2: Run** `npm test`. Expected: FAIL (not exported).
- [ ] **Step 3: Implement** in `src/chat.ts`; export from `src/index.ts` under `// Utilities`.
- [ ] **Step 4: Run** `npm test`. Expected: PASS.
- [ ] **Step 5: Commit** `feat: add chat helpers (elapsed, stick-to-bottom, send key)`.

### Task 3: Chat components

**Files:**
- Create: `src/components/chat.tsx`, `src/hooks/useNow.ts`
- Modify: `src/index.ts`, `src/styles/components.css` (append a `/* ---- chat ---- */` section, arcade look), `src/styles/glass.css` (glass overrides)

**Interfaces:**
- Consumes: `fmtElapsed`, `isNearBottom`, `isSendKey` (Task 2); `Button` (existing).
- Produces:
  - `useNow(intervalMs?: number): number`: re-renders every interval (default 1000), returns `Date.now()`.
  - `Spinner({ size?: "sm" | "md"; label?: string })`: `role="status"` when labelled.
  - `ChatMessage({ role: "user" | "assistant" | "system"; children: ReactNode; time?: ReactNode; actions?: ReactNode })`: class `msg msg--{role}`; actions render beside assistant bubbles, revealed on hover/focus-within.
  - `MessageList({ children: ReactNode; stickKey: unknown; forceKey?: unknown; empty?: ReactNode; className?: string })`: scroll container. When `stickKey` changes it scrolls to bottom only if `isNearBottom` was true before the change; when `forceKey` changes it always scrolls to bottom.
  - `ToolActivity({ label: string })`: pill with `Spinner`, class `tool-activity`.
  - `WorkingIndicator({ label: string; startedMs: number })`: spinner + label + `fmtElapsed(startedMs, useNow())`, `role="status"`.
  - `Composer({ value: string; onChange(v: string): void; onSend(): void; placeholder?: string; disabled?: boolean; sendLabel?: string; extra?: ReactNode })`: single-line `<input>` + primary send button; Enter via `isSendKey` (read `e.nativeEvent.isComposing`); send disabled when `disabled` or `value.trim() === ""`.

- [ ] **Step 1: Implement** the hook and components above.
- [ ] **Step 2: Arcade CSS** (append to components.css): bubbles as pixel-framed blocks using existing tokens (`--panel-2`, `--accent`), composer as `.control input` + `.btn--primary`. Bubbles: `white-space: pre-wrap; overflow-wrap: anywhere; max-width: 80%`.
- [ ] **Step 3: Glass CSS** (glass.css): assistant bubble = `--surface` + `--surface-line` + blur, radius 16px; user bubble = `--accent-grad`, white text; time 10.5px at .5 opacity; `.tool-activity` = `--tool-bg`/`--tool-ink`, 999px; working row = `rgba(255,255,255,.05)` pill-ish 16px radius; composer bar `--surface-bar` with top `--surface-line`, input 999px radius, send button gradient 999px. Match `.superpowers/brainstorm/46024-1795123920/content/glass-v2.html` (akane repo) "Vivid".
- [ ] **Step 4: Verify** `npm run typecheck && npm test && npm run build`. Expected: all pass. `git diff main -- src/styles/theme.css` empty; `git diff main -- src/styles/components.css` shows only added lines (`git diff main --numstat -- src/styles/components.css` second column `0`).
- [ ] **Step 5: Commit** `feat: add chat components`.

### Task 4: Generic components Akane needs

**Files:**
- Create: `src/components/layout.tsx`
- Modify: `src/index.ts`, `src/components/forms.tsx`, `src/styles/components.css` (append), `src/styles/glass.css`

**Interfaces:**
- Produces:
  - `IconButton({ label: string; active?: boolean } & ButtonHTMLAttributes<HTMLButtonElement>)`: square icon button; `label` becomes `aria-label` and `title`.
  - `Card({ children; className?; tone?: Tone; as?: "div" | "li" | "article" })`: unheaded framed surface (Panel without `h2`).
  - `Meter({ label: string; percent: number; sub?: ReactNode })`: clamps percent to 0–100; bar colour green < 70, orange < 90, else red (SystemPanel's GaugeCard thresholds; confirm in `pnd-mcp/ui/src/components/SystemPanel.tsx` and copy them).
  - `NavRail({ children })` + `NavRailItem({ label: string; active?: boolean; onClick(): void; children /* icon */ })`: vertical icon rail.
  - `TextInput` gains optional `label` (omit → no label span, use `aria-label={placeholder}`), plus `disabled?`, `onKeyDown?`. `TextField` gains optional `label` the same way. `Select` gains optional `label`. Existing call shapes keep working.
- [ ] **Step 1: Implement** the components and the optional-label changes.
- [ ] **Step 2: CSS** arcade base (appended) + glass overrides (rail on `--surface-bar`, active item tinted `--accent` at 16%, meter track `rgba(255,255,255,.08)` 999px).
- [ ] **Step 3: Verify** as in Task 3 step 4.
- [ ] **Step 4: Commit** `feat: add IconButton, Card, Meter, NavRail; optional field labels`.

### Task 5: Docs and release v0.2.0

**Files:** Modify `README.md`, `package.json` (`"version": "0.2.0"`).

- [ ] **Step 1: README:** add a "Themes" section (`data-theme`, `resolveTheme`/`applyTheme`, glass tokens table from Task 1, `data-effects` behaviour, arcade is the default) and add every new export to the "What's in it" table. Replace the Silkscreen-only description in the intro with "two themes: arcade and glass".
- [ ] **Step 2: Verify** `npm run typecheck && npm test && npm run build`. Expected: pass.
- [ ] **Step 3: Commit** `release: v0.2.0`, merge `glass-theme` into `main`, `git tag v0.2.0`.
- [ ] **Step 4: Ask the user** before `git push origin main v0.2.0`. Task 12 needs the pushed tag; tasks 6–11 don't.

---

## Part B: Akane UI (pnd-mcp `ui/`)

Tasks 7–11 share one check, called **the Tailwind check**: in each file the task touches, no `className` contains a Tailwind utility. Run:

```bash
grep -nE 'className=[{"`][^>]*\b(flex|grid|p[xytrbl]?-[0-9]|m[xytrbl]?-[0-9]|gap-|text-(xs|sm|lg|zinc|gray|teal|blue|neon)|bg-|border-|rounded|w-|h-[0-9]|items-|justify-|opacity-|hover:|shrink|truncate|overflow-)' <files>
```

Expected: no output. Each task also runs `npm run build` (tsc + vite). Expected: passes.

Akane-only styles go in `src/styles/app.css`, one commented section per component, using only library tokens (`--surface`, `--accent`, `--accent-grad`, `--ink`, `--muted`, `--radius`, …) and class names prefixed by the component (`.chat-*`, `.voice-*`, `.log-*`, …).

### Task 6: Install the library and switch the theme

**Files:**
- Modify: `package.json`, `src/main.tsx`, `src/index.css`, `src/hooks/useDannState.ts:378-381`, `src/types.ts:85`, `index.html`
- Create: `src/styles/app.css`
- Delete: `src/theme.css`, `public/fonts/Silkscreen-*.ttf` (and any `@font-face` pointing at them)

**Interfaces:**
- Consumes: `resolveTheme`, `applyTheme` (Task 1).
- Produces: `src/styles/app.css` (empty sections are fine), imported after the library CSS.

- [ ] **Step 1:** `npm install ../../pnd-lib-react` (a `file:` dependency on the local clone during development; Task 12 replaces it with the tag).
- [ ] **Step 2:** `main.tsx` imports `pnd-lib-react/styles.css`, then `./index.css`, then `./styles/app.css`. Remove `@import './theme.css'` from `index.css`. Leave the Tailwind directives in place until Task 12.
- [ ] **Step 3:** `setPersona`: `applyTheme(resolveTheme(persona.theme, 'glass'))`. Update the comment and the `types.ts` comment (`"glass" | "arcade"; empty = glass`). `index.html`: `<html lang="en" data-theme="glass">` (drop `class="dark"`) so the first paint is glass.
- [ ] **Step 4: Verify** `npm run build` passes; `grep -rn "Silkscreen\|theme.css" src index.html public` prints nothing.
- [ ] **Step 5: Commit** `ui: depend on pnd-lib-react, glass theme by default`.

### Task 7: Chat panel

**Files:** Modify `src/components/ChatPanel.tsx`, `src/index.css` (delete `.typing-dots`, `.work-spinner*`, `.work-shimmer`, `.voice-dann-bubble`, `.voice-user-bubble`, `.read-aloud-*` once unused), `src/styles/app.css`.

**Interfaces:**
- Consumes: `ChatMessage`, `MessageList`, `Composer`, `ToolActivity`, `WorkingIndicator`, `IconButton`, `Button`, `Select`, `TextInput`, `EmptyState`, `Banner`, `Tag`, `Spinner`, `relTime` (library).

- [ ] **Step 1:** Replace the local `relTime`, `TypingDots`, `WorkingIndicator`, `elapsed`, `MessageBubble` and the raw input/button with library components. Keep `TOOL_ACTIVITY`/`activityLabel` and `SpeakerIcon` local. Read-aloud = `IconButton` in `ChatMessage`'s `actions` (`active` while reading). `pending_job.started` is seconds: pass `startedMs={job.started * 1000}`. Message `ts` is seconds: `time={fmtTime(m.ts * 1000)}`.
- [ ] **Step 2:** `MessageList` gets `stickKey={active.messages.length + (sending ? 1 : 0)}` and `forceKey` = a counter incremented in `handleSend` and when `activeId` changes. Remove `bottomRef`.
- [ ] **Step 3:** Stream sidebar and header use `Button`, `IconButton`, `Tag` (focus area), `Spinner size="sm"` (pending job), with layout classes in `app.css` (`.chat-streams`, `.chat-stream`, `.chat-stream.is-active`, `.chat-head`). Error line → `Banner tone="error"`.
- [ ] **Step 4: Manual check** with `akane dev` against this checkout (run the UI with `npm run dev` from `pnd-mcp/ui` while the akane API is up): send a message, see `ToolActivity` while sending; scroll up in a long chat, trigger a server-posted message (or append via devtools) and confirm the view stays put; paste a 300-char URL and a multi-line reply, both wrap; type with the macOS Japanese IME and confirm Enter commits the composition without sending.
- [ ] **Step 5:** Tailwind check on `ChatPanel.tsx`; `npm run build`.
- [ ] **Step 6: Commit** `ui: chat panel on pnd-lib-react`.

### Task 8: App shell

**Files:** Modify `src/App.tsx`, `src/components/StatusBar.tsx`, `src/components/LeftNav.tsx`, `src/components/focus/FocusMode.tsx`, `src/styles/app.css`.

- [ ] **Step 1:** Tab bar → library `Tabs` (persona tab keeps its focus-mode button: render it as an `IconButton` next to the `Tabs`). Loading fallbacks → `EmptyState`. Layout (`.app`, `.app-body`, `.app-main`, stacked absolutely-positioned panes, keep `opacity:0; pointer-events:none` hiding so canvases survive) → `app.css`.
- [ ] **Step 2:** `LeftNav` → `NavRail`/`NavRailItem`, keeping its icons. `StatusBar` → `Tag`/`StatusBadge` for mode and pipeline stage (stage colours from status tokens), `Button` for restart. `FocusMode` overlay → glass surface.
- [ ] **Step 3:** Tailwind check on all four files; `npm run build`.
- [ ] **Step 4: Commit** `ui: app shell on pnd-lib-react`.

### Task 9: Voice and terminal

**Files:** Modify `src/components/VoicePanel.tsx`, `src/components/VoiceWidget.tsx`, `src/components/voice/StateOrb.tsx`, `src/components/TerminalIndicator.tsx`, `src/components/TerminalOutput.tsx`, `src/components/TerminalPane.tsx`, `src/index.css` (move `.dann-orb*`, `.dann-equalizer`, `.dann-eq-bar`, `.voice-widget` into `app.css` as `.voice-orb*`, `.voice-eq*`, `.voice-widget`, recoloured: idle muted, wake `--accent`, recording `--accent` pulse, thinking `--accent-2`), `src/styles/app.css`.

- [ ] **Step 1:** `TerminalOutput`: delete local `StatusBadge`, `CopyButton`, `relativeTime`; use the library's (`relTime`). Check the status values it passes map onto the library's `running|done|error|stopped|idle` classes; map any others explicitly.
- [ ] **Step 2:** `TerminalPane` xterm theme: background `#140c1c`, foreground `#f3eef8`, cursor `#ff2d55`, selection `rgba(139,44,245,.35)`, ANSI red `#ff4d6d`, magenta `#c084fc`; keep the other ANSI colours. Wrap the terminal in a `Card`.
- [ ] **Step 3:** Voice panel/widget/indicator: `Card`, `IconButton` (mic toggle), `Button`, `Timestamp`/`relTime`, `Tag`; `TraceBar` stays local with `app.css` styles.
- [ ] **Step 4:** Tailwind check on all six files; `npm run build`.
- [ ] **Step 5: Commit** `ui: voice and terminal on pnd-lib-react`.

### Task 10: Content panels

**Files:** Modify `src/components/FocusAreasPanel.tsx`, `src/components/ModulesPanel.tsx`, `src/components/NotesPanel.tsx`, `src/components/TasksPanel.tsx`, `src/components/PromptBuilderPanel.tsx`, `src/styles/app.css`.

- [ ] **Step 1:** Each panel: `Panel` for headed sections, `Card` for items, `Button`/`IconButton`, `TextInput`/`TextField`/`Select`/`Checkbox` (label-less where the current UI has no label), `EmptyState`, `Banner`, `Tag` (module status, model labels), library `relTime` replacing local copies (note `FocusAreasPanel` passes seconds: multiply by 1000).
- [ ] **Step 2:** Tailwind check on all five files; `npm run build`.
- [ ] **Step 3: Commit** `ui: content panels on pnd-lib-react`.

### Task 11: Data panels

**Files:** Modify `src/components/LogPanel.tsx`, `src/components/SystemPanel.tsx`, `src/components/MetricsPage.tsx`, `src/components/focus/ActivityFeed.tsx`, `src/components/focus/DevTeamJobs.tsx`, `src/index.css` (drop `.metrics-bar`, `.recharts-tooltip-wrapper` overrides into `app.css` restyled), `src/styles/app.css`.

- [ ] **Step 1:** `SystemPanel` `GaugeCard` → `Meter`. `LogPanel` filters → `Select`/`TextInput`/`Checkbox`, rows mono, level colours from status tokens, library `relTime`. `DevTeamJobs` → `StatusBadge` + `relTime`.
- [ ] **Step 2:** `MetricsPage` recharts: read colours once from CSS (`getComputedStyle(document.documentElement).getPropertyValue('--accent')` etc.) into a small `chartColors()` helper in the same file; series 1 `--accent`, series 2 `--accent-2`, grid `--surface-line`, axis text `--muted`; tooltip styled as a glass surface.
- [ ] **Step 3:** Tailwind check on all five files; `npm run build`.
- [ ] **Step 4: Commit** `ui: data panels on pnd-lib-react`.

### Task 12: Remove Tailwind and pin the library

**Files:** Modify `package.json`, `package-lock.json`, `src/index.css`; Delete `tailwind.config.ts`, `postcss.config.cjs`.

- [ ] **Step 1:** Run the Tailwind check over `src/**/*.tsx`. Expected: no output (fix stragglers first).
- [ ] **Step 2:** Remove `@tailwind` directives and any rules in `index.css` that patch Tailwind classes (`.border-blue-600`, `.bg-green-600`, `.bg-violet-600`, `.bg-zinc-700`, …). Move anything still needed to `app.css`; delete `index.css` if empty and its import.
- [ ] **Step 3:** `npm uninstall tailwindcss postcss autoprefixer`; delete the two config files.
- [ ] **Step 4:** After the user has pushed `v0.2.0` (Task 5 step 4): `npm install github:R3dPnd/pnd-lib-react#v0.2.0`. `package.json` must show `"pnd-lib-react": "github:R3dPnd/pnd-lib-react#v0.2.0"`, no `file:`.
- [ ] **Step 5: Verify** `npm run build` passes; `grep -n "tailwind\|postcss\|autoprefixer\|file:" package.json` prints nothing; `cd .. && .venv/bin/pytest tests -q` (pnd-mcp's Python tests) passes or matches its pre-existing failures on `persona-agnostic`.
- [ ] **Step 6: Commit** `ui: drop Tailwind; pin pnd-lib-react v0.2.0`. Ask the user before pushing `glass-ui` / merging into `persona-agnostic`.

---

## Part C: Akane

### Task 13: Config, tests and submodule bump

**Files:** Modify `config.yaml:17`, `tests/integration/test_persona_config.py:66` and `:203-204`; submodule `runtime`.

- [ ] **Step 1: Update tests first.** Line 66: `assert p.theme == "glass"`. Replace `test_runtime_ui_has_the_rose_theme` with:

```python
def test_runtime_ui_uses_pnd_lib_react():
    pkg = json.loads((RUNTIME_DIR / "ui" / "package.json").read_text())
    assert pkg["dependencies"]["pnd-lib-react"].startswith("github:R3dPnd/pnd-lib-react#v")
    assert "tailwindcss" not in pkg.get("devDependencies", {})
```

(add `import json` if missing).
- [ ] **Step 2: Run** `.venv/bin/pytest tests/integration/test_persona_config.py -q`. Expected: the two tests FAIL.
- [ ] **Step 3:** `config.yaml`: `theme: glass            # dashboard theme: glass | arcade (pnd-lib-react)`. Bump the submodule: `cd runtime && git fetch && git checkout <glass-ui merge commit on persona-agnostic> && cd .. && git add runtime`. Then `cd runtime/ui && npm install`.
- [ ] **Step 4: Run** `.venv/bin/pytest tests --cov=launcher`. Expected: PASS, launcher coverage ≥ 95%.
- [ ] **Step 5: Commit** `Bump runtime: glass UI on pnd-lib-react`.

### Task 14: Visual verification

- [ ] **Step 1:** `akane dev --voice`. Screenshot each tab (Akane chat, Focus Areas, Modules, Notes, Metrics, System), the voice panel, voice widget, log panel open, terminal indicator open, focus mode. Save under the session scratchpad.
- [ ] **Step 2:** Compare against the Vivid mockup and the Global Constraints: no pixel font anywhere (`document.fonts` has no loaded Silkscreen: run `[...document.fonts].filter(f => f.status === 'loaded').map(f => f.family)` in devtools), gradient background, glass surfaces, gradient user bubbles and send button.
- [ ] **Step 3: Functional pass:** send a chat (tool chip, then reply), start a background job if one is handy (working indicator with timer), toggle voice, read a reply aloud and stop it, open/close focus mode with Cmd+Shift+F, filter the log panel.
- [ ] **Step 4: Narrow width:** resize to 390 px wide (the Tailscale phone case); nothing scrolls horizontally on the chat tab.
- [ ] **Step 5: Arcade sanity:** set `theme: arcade` in `config.local.yaml`, reload: library components render arcade and nothing crashes (Akane's own pieces may look plain; that's accepted by the spec). Revert.
- [ ] **Step 6:** Report findings to the user with screenshots; fix regressions in the owning task's files and re-run that task's checks.
