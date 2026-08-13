# Rendering
Active contributors: Zachary BENSALEM


How the TUI draws the operator timeline: the pi-tui main-screen lifecycle, the alternate-screen layout, message rendering, syntax highlighting, themes, keybindings, and the working icon.

## Purpose

The TUI renders one chronological white-and-gray execution timeline in an alternate-screen viewport. Every message kind (text, reasoning, code, output, tool, result, skill, attachment, artifact, usage, warning, error) has a distinct renderer, and all of them go through one theme engine that adapts contrast to the actual terminal background. The transcript is a follow-end scroll view: new output re-follows the end, and the operator scrolls with PgUp/PgDn/Home/End or the mouse wheel.

## Directory layout

```text
tools/fleet-tui/src/tui/
├── application.ts        # pi-tui main-screen lifecycle + input handling
├── screen.ts             # alternate-screen layout (VStack regions)
├── transcript.ts         # transcript rendering with message cache
├── message-renderer.ts   # per-kind message renderers
├── terminal-text.ts      # terminal-safe text sanitization
├── syntax-highlight.ts   # highlight.js subset + scope mapping
├── theme.ts              # theme engine, adaptive surfaces, ANSI factories
├── themes/palette.ts     # tokens, builtin palettes, custom JSON themes
├── keybindings.ts        # fleet binding names + default keys
├── keybinding-hints.ts   # dim key-hint formatting
├── working-icon.ts       # ◇ ◈ ◆ ◈ pulse frames
├── format.ts             # duration/bytes/tokens/short-id formatters
└── tests/                # message-renderer, theme, transcript, viewport tests
```

## Key abstractions

| Type | File | Description |
| --- | --- | --- |
| Application lifecycle | `tools/fleet-tui/src/tui/application.ts` | `createFleetTui` start/stop, keybindings, theme init, draft restore. |
| Layout | `tools/fleet-tui/src/tui/screen.ts` | `FleetScreen` VStack and its pinned regions. |
| Transcript | `tools/fleet-tui/src/tui/transcript.ts` | `TranscriptComponent` with an identity-keyed render cache. |
| Message rendering | `tools/fleet-tui/src/tui/message-renderer.ts` | `renderMessage` per kind, Markdown cache, cards/panels/surfaces. |
| Text safety | `tools/fleet-tui/src/tui/terminal-text.ts` | `terminalSafeText`/`terminalSafeLine`. |
| Syntax highlighting | `tools/fleet-tui/src/tui/syntax-highlight.ts` | highlight.js subset mapped to theme tokens. |
| Theme engine | `tools/fleet-tui/src/tui/theme.ts` | `FleetTheme` ANSI factory, adaptive surface blending, selection contrast. |
| Palettes | `tools/fleet-tui/src/tui/themes/palette.ts` | Token vocabulary, dark/light builtins, custom JSON themes + watcher. |
| Keybindings | `tools/fleet-tui/src/tui/keybindings.ts` | Fleet binding declarations. |
| Hints | `tools/fleet-tui/src/tui/keybinding-hints.ts` | `keyHint`/`keyText` formatting. |
| Working icon | `tools/fleet-tui/src/tui/working-icon.ts` | `◇ ◈ ◆ ◈` still-working pulse frames. |

## Main-screen lifecycle

`tools/fleet-tui/src/tui/application.ts` is the pi-tui main screen. `createFleetTui` constructs the terminal, the `TuiAltScreen`, the `RunController`, the `Editor` with autocomplete, and the `ConversationStore`; it hydrates the store with the initial durable events and wires the `FleetScreen` as the layout root. `start()` subscribes to store changes, installs the input listener, queries the terminal color scheme and background color, and focuses the editor. `stop()` cancels a busy Run, flushes the draft, stops the theme watcher, disposes the screen, and drains terminal input.

The input listener maps the fleet keybindings: Esc interrupts a busy Run, Ctrl+C clears the editor (pressed twice while empty it exits), Ctrl+D exits from an empty editor, Ctrl+Z suspends the process, and Ctrl+O toggles the latest foldable card. Submit routes through `parseInput` and then either a command handler or `submitText`, which hands the prompt to `RunController`.

## Alternate-screen layout

`tools/fleet-tui/src/tui/screen.ts` builds the viewport as a `VStack` with four pinned regions:

- The transcript `ScrollView` (`follow: "end"`, primary, auto scrollbar) grows into every free row.
- The activity strip shows a bordered loader with a pulsing frame, names the current action (preparing, tool, RLM step, replay, cancellation), and lists secondary metrics (steps, tool count, short trace id, Esc cancel).
- The editor sits below the strip.
- The footer reports committed input/output tokens, execution metrics, outcome, and delivery mode, memoized on the messages array reference so keystrokes and loader ticks cost O(1).

The transcript viewport is app-owned: the mouse wheel scrolls it and drag selects text for copy. `tools/fleet-tui/src/tui/transcript.ts` renders the message list with a per-message cache keyed on object identity plus width, so frames that touch no message return the previous render unchanged.

## Message rendering

`tools/fleet-tui/src/tui/message-renderer.ts` renders every message kind. Narrative text (user, assistant, system) is rendered as pi-tui Markdown with a `MessageRenderCache` that reuses the parsed component across frames. Reasoning, code, output, result, skill, attachment, artifact, usage, warning, and error each have a dedicated renderer. Tool cards share one panel surface with input/output previews bounded to 4,000 characters; multi-line tool errors collapse to their last meaningful line by default. Code and output cards cap at 200 wrapped lines with a skip marker. Streaming text appends a dimmed cursor block. Structured results render as label/value rows with a prominent scalar.

`tools/fleet-tui/src/tui/terminal-text.ts` sanitizes every untrusted string before it reaches the terminal: `terminalSafeText` strips terminal control sequences and non-printing characters, and `terminalSafeLine` collapses whitespace for single-line metadata.

## Syntax highlighting

`tools/fleet-tui/src/tui/syntax-highlight.ts` runs highlight.js 10.7.3 with a core subset of languages (python, bash, css, go, javascript, json, markdown, rust, sql, typescript, xml, yaml). It maps highlight scopes to theme tokens (`syntaxComment`, `syntaxKeyword`, `syntaxFunction`, and so on), wraps each line in the theme's ANSI colors, and falls back to the code-block token when a language is unknown or highlighting throws.

## Themes

`tools/fleet-tui/src/tui/theme.ts` is the theme engine. `FleetTheme` produces ANSI truecolor or 256-color sequences from a `Palette`. Adaptive contrast is the distinctive part: `surfaceBackgroundColor` blends a surface token away from the terminal's reported background (from the OSC 11 query) until the luminance delta passes a threshold, so user-message and panel surfaces stay visible on dark and light terminals alike. `selectionBackgroundColor` does the same for selection with a higher contrast floor. `initTheme` resolves `FLEET_TUI_THEME` first, then the persisted selection; `setTheme` applies and persists a theme; `onThemeChange` re-renders the screen.

`tools/fleet-tui/src/tui/themes/palette.ts` defines the token vocabulary (46 color and background tokens), the builtin `dark` and `light` palettes, and custom JSON themes from `$FLEET_TUI_STATE_DIR/themes/*.json` with optional `vars` references. A malformed custom theme is ignored, and a file watcher hot-reloads the active custom theme. The selection persists to `$FLEET_TUI_STATE_DIR/theme`.

## Keybindings

`tools/fleet-tui/src/tui/keybindings.ts` declares the fleet bindings on top of pi-tui's `KeybindingsManager`:

- `fleet.interrupt`: Escape, cancel the active Run
- `fleet.clearOrExit`: Ctrl+C, clear the editor; twice while empty exits
- `fleet.exit`: Ctrl+D, exit when the editor is empty
- `fleet.suspend`: Ctrl+Z, suspend the process
- `fleet.toggleFold`: Ctrl+O, toggle the latest tool/code/output card

`tools/fleet-tui/src/tui/keybinding-hints.ts` formats dim key hints (Esc/↑↓/PgUp) for footers and fold hints.

## Working icon

`tools/fleet-tui/src/tui/working-icon.ts` exports the `◇ ◈ ◆ ◈` pulse frames at 250 ms; the activity strip and running markers use them to show progress without redrawing text.

## Render pipeline

```mermaid
graph TD
    STORE[ConversationStore state] --> SCREEN[FleetScreen VStack]
    SCREEN --> TX[TranscriptComponent]
    TX --> RENDER[renderMessage per kind]
    RENDER --> MD[pi-tui Markdown + MessageRenderCache]
    RENDER --> HL[highlightCode syntax-highlight.ts]
    RENDER --> SAFE[terminalSafeText / terminalSafeLine]
    MD --> THEME[FleetTheme ANSI factory]
    HL --> THEME
    SAFE --> THEME
    THEME --> PAL[palette.ts dark/light + custom JSON]
    STORE --> ACTIVITY[ActivityComponent pulse + loader]
    STORE --> FOOTER[FooterComponent memoized metrics]
    ACTIVITY --> ICON[working-icon.ts frames]
```

## Integration points

- Store: `tools/fleet-tui/src/tui/store.ts` is the renderer-neutral source of truth; `FleetScreen` subscribes to it.
- API: theme selection persists to `$FLEET_TUI_STATE_DIR/theme`; `FLEET_TUI_THEME` overrides it at startup.
- Backend: rendered tool names and statuses come from the SSE projection (`src/fleet_rlm/api/sse.py`); usage and trace data come from `messageMetadata` and `data-usage`.

## Entry points for modification

- Change the viewport layout or pinned regions in `tools/fleet-tui/src/tui/screen.ts`.
- Add a message kind renderer in `tools/fleet-tui/src/tui/message-renderer.ts` (and its message type in `tools/fleet-tui/src/tui/store.ts`).
- Add a theme token in `tools/fleet-tui/src/tui/themes/palette.ts` and its value in both builtin palettes.
- Change adaptive blending thresholds in `tools/fleet-tui/src/tui/theme.ts`.
- Change the language set or scope mapping in `tools/fleet-tui/src/tui/syntax-highlight.ts`.

## Key source files

| File | Role |
| --- | --- |
| `tools/fleet-tui/src/tui/application.ts` | Main-screen lifecycle and input handling. |
| `tools/fleet-tui/src/tui/screen.ts` | Alternate-screen layout. |
| `tools/fleet-tui/src/tui/transcript.ts` | Transcript rendering with caching. |
| `tools/fleet-tui/src/tui/message-renderer.ts` | Per-kind message rendering. |
| `tools/fleet-tui/src/tui/terminal-text.ts` | Terminal-safe text sanitization. |
| `tools/fleet-tui/src/tui/syntax-highlight.ts` | highlight.js subset. |
| `tools/fleet-tui/src/tui/theme.ts` | Theme engine and adaptive contrast. |
| `tools/fleet-tui/src/tui/themes/palette.ts` | Palettes and custom theme loading. |
| `tools/fleet-tui/src/tui/keybindings.ts` | Fleet keybindings. |
| `tools/fleet-tui/src/tui/working-icon.ts` | Pulse frames. |

See the [fleet-tui index](applications--fleet-tui) for the full client and its entry points, and [Patterns and conventions](how-to-contribute--patterns-and-conventions) for the TypeScript style rules.
