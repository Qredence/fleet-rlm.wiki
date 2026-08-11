# Fleet TUI rendering and state projection
Active contributors: Zachary BENSALEM

Fleet TUI keeps the data model independent from pi-tui widgets. SSE chunks
and committed Turn parts both become store events, the reducer produces one
state shape, and renderers turn that state into native terminal scrollback.
This is the client-side counterpart to the backend's separation between live
Runtime Events, public SSE chunks, and durable Turn parts.

See [Fleet TUI](applications--fleet-tui), [native streaming](features--native-streaming),
and [sessions and history](systems--sessions-history).

## Store and reducer

`tools/fleet-tui/src/tui/store.ts`
defines the renderer-neutral `ConversationStore`. Its state contains:

- the active Session identity, title, status, and resumed/new marker;
- ordered `Message` values;
- Run phase, delivery (`live` or `replay`), outcome, timing, checkpoint,
  trace ID, Tool count, and step counters;
- pending exact Skill selections for the next Turn.

State changes go through `store.dispatch()`. `reduce()` is pure, and listeners
are notified only when the resulting state object changes. There is no direct
widget mutation or second mutable transcript model.

The Run phases are `idle`, `submitting`, `running`, `cancelling`,
`completed`, and `error`. Terminal transitions settle streaming assistant
text, code, and interpreter-output messages so a partial card does not remain
marked live after a finish, cancellation, or interruption. `message/upsert`
replaces by message ID, increments Tool counts only for new Tool messages, and
inserts reasoning before same-step code/output when reconciliation evidence
arrives out of display order.

Session hydration reduces a supplied event list over a fresh state, then
resets the transient Run state. This makes `/resume` and startup replay atomic:
committed history replaces the local view without pretending the historical
Run is still active. Pending Skill selections are restored separately when
switching Sessions.

## Live projection

`tools/fleet-tui/src/tui/projection.ts`
contains `LiveTurnProjector`, which is stateful for one stream. It maps:

| UI chunk | Store result |
| --- | --- |
| `start` | Run ID, live/replay delivery, and optional trace |
| `start-step` / `finish-step` | Started/completed step counters |
| `data-status` | Activity phase and detail |
| reasoning start/delta/end | One accumulated reasoning message per stream |
| text start/delta/end | Streaming assistant text, later converted to Result narrative when needed |
| Tool input/output/error | One Tool card with running/success/error status |
| `data-rlm-code` / `data-rlm-output` | Stable per-step code/output cards with delta accumulation |
| Skill, Attachment, warning, Artifact, usage | Typed evidence messages |
| `data-structured-result` | Structured Result with schema identity and optional narrative |
| `finish` / `abort` | Completed, failed, or cancelled Run state |
| `error` | Error message plus error state on a later finish |

The projector canonicalizes reasoning IDs when the backend emits a
`:canonical` reconciliation occurrence, tracks repeated evidence IDs without
collapsing distinct occurrences, and gives stream code/output stable IDs.
Structured Results replace scalar-only narrative duplication: if assistant
text merely repeats a single scalar result, the duplicate narrative is
omitted; otherwise the narrative is retained.

## Durable replay projection

`projectDurableTurns()` converts generated API `FleetTurn` parts into the
same `Message` union. It tracks the current RLM step from `data-step`, maps
durable text, reasoning, dynamic Tools, code/output, Skills, Attachments,
warnings, Artifacts, usage, and structured Results, and never re-runs the
model.

Durable replay also surfaces a persisted MLflow trace ID as a warning-style
trace marker. Usage messages receive an execution summary derived from the
projected evidence. A committed Turn is therefore rendered with the same
cards as a live Turn while preserving the `replay` delivery state.

## Timeline components

`FleetScreen` is a pi-tui `Container` with four children:

1. `TranscriptComponent`, which renders the Session header, pending Skills,
   and ordered messages;
2. an activity loader;
3. the pi-tui editor;
4. a footer with controls and observed usage.

The activity component starts the loader only while the Run is busy. Its
action text prioritizes a running Tool, status detail, replay, active RLM
step, and generic RLM execution. The footer reports observed committed
input/output tokens, iteration/sub-LM/host/error metrics, duration, outcome,
and replay. Missing telemetry remains `—`.

`TranscriptComponent` retains all messages and renders them in order. It
uses two caches: a message cache keyed by message object identity and width,
and a Markdown component cache keyed by message identity. Streaming dispatches
create new message objects, so only changed content invalidates; unchanged
cards are reused. Removed messages are evicted from both caches.

## Native terminal presentation

`message-renderer.ts` renders:

- user and assistant/system text through pi-tui Markdown, including lists,
  links, quotes, fenced code, and tables;
- reasoning as an italic muted card;
- RLM code as syntax-highlighted Python and interpreter output as a code card;
- Tool input/output as redacted JSON with status-specific surfaces;
- structured Results as prominent scalars, labeled rows, and optional
  narrative;
- Skill, Attachment, Artifact, usage, warning, and error lines.

The theme supports dark/light terminal schemes and truecolor/256-color
capabilities. `terminalSafeText` removes terminal control sequences and
control-format characters while preserving Markdown newlines/tabs.
Single-line metadata goes through `terminalSafeLine`. Structured and Tool
values are redacted by sensitive-key patterns before JSON display.

The client deliberately uses native terminal scrollback rather than a
transcript viewport. It does not capture the mouse, clip old evidence, or
collapse cards. Partial text, code, and output retain stable streaming cards
until the reducer settles them.

## Source and test map

| Concern | Full repository-root path |
| --- | --- |
| Store state, events, reducer, hydration | `tools/fleet-tui/src/tui/store.ts` |
| Live and durable projection | `tools/fleet-tui/src/tui/projection.ts` |
| Screen, activity loader, footer | `tools/fleet-tui/src/tui/screen.ts` |
| Transcript ordering and render cache | `tools/fleet-tui/src/tui/transcript.ts` |
| Message cards and Markdown | `tools/fleet-tui/src/tui/message-renderer.ts` |
| Themes and terminal capabilities | `tools/fleet-tui/src/tui/theme.ts` |
| Formatting, redaction, and terminal safety | `tools/fleet-tui/src/tui/format.ts`, `tools/fleet-tui/src/tui/terminal-text.ts` |
| Execution and usage summaries | `tools/fleet-tui/src/tui/execution-summary.ts`, `tools/fleet-tui/src/tui/usage-summary.ts` |
| Store/projection/render tests | `tools/fleet-tui/src/tui/tests/store.test.ts`, `tools/fleet-tui/src/tui/tests/projection.test.ts`, `tools/fleet-tui/src/tui/tests/transcript.test.ts`, `tools/fleet-tui/src/tui/tests/message-renderer.test.ts` |

## Related pages

- [SSE pipeline](applications--fleet-tui--sse-pipeline)
- [Commands and operator controls](applications--fleet-tui--commands)
- [Runtime Events and Tools](systems--rlm-runtime--events-and-tools)
- [Artifacts](systems--artifacts)
