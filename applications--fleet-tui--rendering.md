# Rendering

Active contributors: Zachary BENSALEM, Zochory

The rendering layer turns the `ConversationStore` state into terminal frames via `@earendil-works/pi-tui@0.84.0`. It is deliberately thin: no state lives here, only layout, per-message string rendering, caching, theming, and summarizers. The visual result is a monochrome operator timeline in an alternate-screen follow-end viewport.

## Purpose

Store messages (text, reasoning, tool, code, output, result, skill, attachment, artifact, usage, warning, error) are rendered as a chronological transcript. The layer owns the alternate-screen layout, scroll semantics, card folding, Markdown and syntax highlighting, theme engine, and the per-run metrics shown in the activity strip and footer.

## Directory layout

```text
tools/fleet-tui/src/tui/
├── application.ts          # TuiAltScreen, Editor, input listener, lifecycle
├── screen.ts               # FleetScreen VStack: transcript/activity/editor/footer
├── transcript.ts            # TranscriptComponent with identity-keyed render cache
├── transcript.bench.ts      # frame-cost benchmark (1k/10k/50k history sweeps)
├── message-renderer.ts      # renderMessage per kind + MessageRenderCache (Markdown)
├── terminal-text.ts         # terminalSafeText / terminalSafeLine sanitizers
├── syntax-highlight.ts      # highlight.js core + 12 languages + scope→token map
├── theme.ts                 # theme engine: adaptive surfaces, pi-tui theme factories
├── themes/palette.ts        # ThemeColor/ThemeBackground tokens, dark/light builtins, JSON themes
├── execution-summary.ts     # summarizeExecution per-run telemetry
├── usage-summary.ts         # DSPy usage → observed token counts
├── working-icon.ts          # ◇ ◈ ◆ ◈ pulse frames
├── draft-store.ts           # debounced per-session draft persistence
└── format.ts                # bytes/tokens/duration/id formatting helpers
```

## Key abstractions

| Type / function | File | Role |
| --- | --- | --- |
| `FleetTuiApplicationImpl` | `tools/fleet-tui/src/tui/application.ts` | Owns `TuiAltScreen`, editor, key routing, suspend/stop |
| `FleetScreen` | `tools/fleet-tui/src/tui/screen.ts` | VStack layout: growing transcript + pinned strips |
| `ActivityComponent`, `FooterComponent` | `tools/fleet-tui/src/tui/screen.ts` | Live activity loader and token/metrics footer |
| `TranscriptComponent` | `tools/fleet-tui/src/tui/transcript.ts` | Cached transcript render; per-message identity cache |
| `renderMessage`, `MessageRenderCache` | `tools/fleet-tui/src/tui/message-renderer.ts` | Kind switch and reusable pi-tui `Markdown` components |
| `initTheme`, `setTheme`, `theme` | `tools/fleet-tui/src/tui/theme.ts` | Adaptive-contrast theme engine |
| `summarizeExecution` | `tools/fleet-tui/src/tui/execution-summary.ts` | Iterations, sub-LM calls, host calls, interpreter errors |
| `DraftStore` | `tools/fleet-tui/src/tui/draft-store.ts` | Atomic debounced draft + selection persistence |

## How it works

### Layout

`FleetScreen` stacks four regions: the transcript `ScrollView` (`follow: "end"`, `primary: true`, `grow: 1, shrink: 1`), the activity strip, the editor, and the footer (the last three `shrink: 0` so they never compress). The whole UI lives inside `TuiAltScreen`, created in `tools/fleet-tui/src/tui/application.ts` with mouse enabled and `wheelScrollLines: 3`, so the mouse wheel scrolls the transcript and drag selects text for copy.

Scroll semantics come from pi-tui's `ScrollView`: PgUp/PgDn scroll a page, Home/End jump to top/bottom, and new output re-follows the end. Ctrl+O (`fleet.toggleFold` in `tools/fleet-tui/src/tui/keybindings.ts`) walks messages from the end and folds/unfolds the most recent tool/code/output card; a still-running tool card is skipped. Key hint text (`esc cancel`, fold hints) is formatted by `keyHint`/`keyText` in `tools/fleet-tui/src/tui/keybinding-hints.ts`. Esc cancels the active run, Ctrl+C clears the editor (twice while empty exits), Ctrl+D exits from an empty editor, Ctrl+Z suspends via SIGTSTP and resumes on SIGCONT.

### Caching

`TranscriptComponent` in `tools/fleet-tui/src/tui/transcript.ts` has two caches: a map keyed by message id + object identity + width (streaming dispatches replace the message object, which busts exactly that entry), and a flat-render fast path keyed on the messages array reference so keystrokes and loader ticks replay the previous frame in O(1). `MessageRenderCache` in `tools/fleet-tui/src/tui/message-renderer.ts` reuses pi-tui `Markdown` components across frames, calling `setText` only when content changed. `FooterComponent` memoizes token sums and the execution summary on the same array-reference trick. `tools/fleet-tui/src/tui/transcript.bench.ts` (`pnpm bench:tui`) sweeps 1 000/10 000/50 000-line histories at 300 updates per sample to keep per-frame cost flat as sessions grow.

### Sanitization

Everything painted on screen passes `terminalSafeText`/`terminalSafeLine` in `tools/fleet-tui/src/tui/terminal-text.ts`, which strip terminal control sequences, format characters, and control code points from untrusted backend- or model-originated text before it reaches the terminal.

### Themes

`tools/fleet-tui/src/tui/themes/palette.ts` defines the ~38 `ThemeColor` tokens and `ThemeBackground` surfaces plus the dark and light builtins. Custom themes are JSON files under `$FLEET_TUI_STATE_DIR/themes/*.json` with token overrides and optional `vars`, hot-reloaded through an `fs.watch` watcher; a malformed theme file is ignored, never fatal. The selected name persists to `$FLEET_TUI_STATE_DIR/theme`. `initTheme` in `tools/fleet-tui/src/tui/theme.ts` loads the persisted selection (or `FLEET_TUI_THEME`); `theme.ts` blends card surfaces and selection colors against the queried terminal background with minimum luminance deltas (12 for surfaces, 28 for selection) and falls back to 256-color when truecolor is unavailable. After startup, the app queries the terminal color scheme (OSC) and background color with 150 ms timeouts and re-renders when the answer requires it.

### Metrics

The footer shows observed input/output token sums (`committedTokenCounts` in `tools/fleet-tui/src/tui/usage-summary.ts`, summing DSPy model-keyed usage across snake/camel key variants without inventing missing telemetry) plus the execution summary from `summarizeExecution` in `tools/fleet-tui/src/tui/execution-summary.ts`: iterations, sub-LM calls (`llm_query` + `prompt_count` from `llm_query_batched`), host capability calls (every tool except the `llm_query*` pair and `SUBMIT`), and distinct failed interpreter steps. Counts are reported as `null` ("—") when a "detailed execution events were omitted" warning exists or an unobserved `llm_query` call appears only in code text, so the footer never overstates completeness. During a run, the activity strip shows the `WORKING_ICON_FRAMES` pulse (`◇ ◈ ◆ ◈`), elapsed time, completed/started steps, tool count, a short trace id, and "Esc cancel".

## Integration points

- All render input comes from `tools/fleet-tui/src/tui/store.ts` events produced by the [SSE pipeline](applications--fleet-tui--sse-pipeline); there is no rendering-side fetching.
- The runner's cancel/settlement behavior described in [Commands](applications--fleet-tui--commands) determines when streaming flags settle and spinners stop.
- Theme selection is user-facing through the `/theme` slash command in `tools/fleet-tui/src/tui/commands.ts`.
- Backend usage payloads originate from `src/fleet_rlm/api/sse.py` `data-usage` chunks; see [SSE transport contract](api--sse-stream).

## Entry points for modification

- New message-kind visuals: `renderMessage` in `tools/fleet-tui/src/tui/message-renderer.ts` (add a case; reuse `card`/markdown helpers).
- New theme token or builtin palette: `tools/fleet-tui/src/tui/themes/palette.ts` then consume through `theme.fg`/`theme.surface` in `tools/fleet-tui/src/tui/theme.ts`.
- New syntax scope color: `scopeColors` map in `tools/fleet-tui/src/tui/syntax-highlight.ts`.
- Frame-cost regressions: run `pnpm bench:tui` before changing `TranscriptComponent` caching.

## Key source files

| File | Purpose |
| --- | --- |
| `tools/fleet-tui/src/tui/application.ts` | Alternate-screen app wiring, input routing, drafts (322 lines) |
| `tools/fleet-tui/src/tui/screen.ts` | Layout, activity strip, footer metrics (252 lines) |
| `tools/fleet-tui/src/tui/transcript.ts` | Cached transcript rendering (122 lines) |
| `tools/fleet-tui/src/tui/transcript.bench.ts` | Frame-cost benchmark harness (100 lines) |
| `tools/fleet-tui/src/tui/message-renderer.ts` | Per-kind message rendering + Markdown cache (545 lines) |
| `tools/fleet-tui/src/tui/terminal-text.ts` | Terminal-sequence sanitizers (28 lines) |
| `tools/fleet-tui/src/tui/syntax-highlight.ts` | highlight.js registration and scope mapping (141 lines) |
| `tools/fleet-tui/src/tui/theme.ts` | Theme engine with adaptive contrast (423 lines) |
| `tools/fleet-tui/src/tui/themes/palette.ts` | Token types, builtins, JSON themes and watcher (377 lines) |
| `tools/fleet-tui/src/tui/execution-summary.ts` | Per-run telemetry derivation (105 lines) |
| `tools/fleet-tui/src/tui/usage-summary.ts` | Observed token aggregation (79 lines) |
| `tools/fleet-tui/src/tui/working-icon.ts` | Pulse indicator frames (13 lines) |
| `tools/fleet-tui/src/tui/draft-store.ts` | Debounced atomic draft persistence (95 lines) |
