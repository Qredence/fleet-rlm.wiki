# Rendering

Rendering in Fleet TUI follows a store-and-project architecture: stream chunks and durable turns are converted into store events by one projection layer, state changes only through a pure reducer, and pi-tui components render plain strings from that state. The result is a monochrome operator timeline where all evidence lives statically expanded in native terminal scrollback.

## Purpose

Separate concerns so that transport, state, and drawing stay replaceable: the store is renderer-independent, the projector handles both live and durable paths with identical output, and pi-tui components read state without mutating it.

## Key abstractions

| Abstraction | File | Responsibility |
| --- | --- | --- |
| `ConversationStore` | `tools/fleet-tui/src/tui/store.ts` | Holds `State` (session, messages, run, pending skill selections); `dispatch` feeds a pure `reduce`, listeners repaint |
| `Message` | `tools/fleet-tui/src/tui/store.ts` | 12-kind union: `text`, `reasoning`, `tool`, `code`, `output`, `result`, `skill`, `attachment`, `artifact`, `usage`, `warning`, `error` |
| `Run` | `tools/fleet-tui/src/tui/store.ts` | Per-turn run state with `phase` (`idle`, `submitting`, `running`, `cancelling`, `completed`, `error`), outcome, delivery, counts, and `traceId` |
| `LiveTurnProjector` | `tools/fleet-tui/src/tui/projection.ts` | Stateful chunk-to-event converter for the live stream, with id allocation per occurrence |
| `projectDurableTurns` | `tools/fleet-tui/src/tui/projection.ts` | Projects durable `UIMessageResponse` parts into the same `message/upsert` events |
| `FleetScreen` | `tools/fleet-tui/src/tui/screen.ts` | `Container` with transcript, activity loader, editor, footer |
| `TranscriptComponent` | `tools/fleet-tui/src/tui/transcript.ts` | Renders the session header, pending skills, and all messages with a per-message width-keyed line cache |
| `renderMessage` | `tools/fleet-tui/src/tui/message-renderer.ts` | One function per message kind, Markdown cards, ANSI-safe wrapping |
| `theme` | `tools/fleet-tui/src/tui/theme.ts` | Dark and light palettes over truecolor or 256color, capability-detected |
| `highlightCode` | `tools/fleet-tui/src/tui/syntax-highlight.ts` | highlight.js coloring for RLM interpreter code |

## How it works

```mermaid
flowchart LR
    stream["streamFleetTurn chunks"] --> live["LiveTurnProjector.push"]
    durable["client.listTurns"] --> dur["projectDurableTurns"]
    live --> events["StoreEvent[]"]
    dur --> events
    events --> dispatch["ConversationStore.dispatch"]
    dispatch --> reduce["pure reduce"]
    reduce --> subs["listeners"]
    subs --> screen["FleetScreen"]
    screen --> transcript["TranscriptComponent"]
    transcript --> render["renderMessage + theme"]
```

Live and reload parity is the core rule: `projectDurableTurns` emits the same message shapes as `LiveTurnProjector`, so scrolling back through a resumed session looks identical to having watched it live. Reasoning messages are inserted before the first `code` or `output` message of their step on upsert, and usage messages gain a computed `executionSummary` (iterations, sub-LM calls, host capability calls, interpreter errors) via `summarizeExecution` in `tools/fleet-tui/src/tui/execution-summary.ts`.

Hydration is atomic: `session/hydrate` replays a stored event list into a fresh state and resets run state, used both at startup resumption and by `/resume`.

## Screen composition

`FleetScreen` stacks four children. The transcript renders the `FLEET` header line, session title and status, pinned skills, then every message through a cache keyed on message id and width, cleared on `invalidate`. `ActivityComponent` shows a pi-tui `Loader` with an elapsed timer, a secondary line with steps, tool count, short trace id, and an `Esc cancel` hint, and an action label derived from the busiest in-flight tool or status (`Successfully hydrated`). `FooterComponent` renders keybinding hints and committed token usage (`↑ input ↓ output`) plus the execution summary; it collapses on short or narrow terminals (`rows < 14` or width under 60). `isBusy(run)` gates editing and the Escape cancel path.

Keybindings are declared in `tools/fleet-tui/src/tui/keybindings.ts` via a pi-tui `KeybindingsManager` module augmentation: Escape cancels an active run, Ctrl+C clears the editor and exits on a double press while empty, Ctrl+D exits when empty, Ctrl+Z suspends.

## Theme and formatting

`theme.ts` exposes a named palette (dark default; light applied when the terminal reports a light scheme through `queryTerminalColorScheme`) and a `MarkdownTheme`. Formatting helpers in `tools/fleet-tui/src/tui/format.ts` cover durations, tokens, bytes, redaction, and structured results. `tools/fleet-tui/src/tui/usage-summary.ts` derives committed token counts across messages, tolerating both snake_case and camelCase usage payloads.

## Integration points

- Chunk source: [sse-pipeline.md](applications--fleet-tui--sse-pipeline); `RunController` in `tools/fleet-tui/src/tui/runner.ts` dispatches projected events and maps failures to `run/finish` (pre-stream, restoring the draft into the editor) or `run/interrupted` (mid-stream, with a `/resume` recovery hint).
- Command overlays: `PiCommandPresenter` opens pi-tui overlays that share the store; see [commands.md](applications--fleet-tui--commands).
- Operator view of a streamed Turn: [../../features/turn-execution.md](features--turn-execution).

## Entry points for modification

- New message kind: extend the `Message` union in `store.ts`, add a branch in both projectors in `projection.ts`, and add a renderer in `message-renderer.ts`.
- New status surface: extend `Run` in `store.ts`, reducer cases, and `ActivityComponent`/`FooterComponent` in `screen.ts`.
- New colors: extend `ThemeColor` and both palettes in `theme.ts`; `theme.test.ts` asserts palette coverage.

## Key source files

| File | Notes |
| --- | --- |
| `tools/fleet-tui/src/tui/store.ts` | State types, reducer, cancellation token wiring |
| `tools/fleet-tui/src/tui/projection.ts` | Live and durable projections |
| `tools/fleet-tui/src/tui/screen.ts` | Layout, activity loader, footer |
| `tools/fleet-tui/src/tui/transcript.ts` | Cached message list rendering; `transcript.bench.ts` benchmarks it |
| `tools/fleet-tui/src/tui/message-renderer.ts` | Per-kind rendering |
| `tools/fleet-tui/src/tui/theme.ts`, `format.ts`, `syntax-highlight.ts` | Styling and formatting |

## Related pages

- [Fleet TUI](applications--fleet-tui)
- [SSE pipeline](applications--fleet-tui--sse-pipeline)
- [Commands](applications--fleet-tui--commands)
