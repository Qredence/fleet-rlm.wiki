# TUI and commands

Active contributors: Zachary Bensalem

## Purpose

`src/fleet_rlm/tui/app.py` is the client runtime: it chooses a presentation,
reads the prompt, opens the Turn stream, and dispatches slash commands.
`src/fleet_rlm/tui/commands.py` defines what a command is and what it does.
`src/fleet_rlm/tui/render.py` turns server events into a readable, inspectable
record. The split matters: commands do not know about widgets, and the tracker
does not know about slash commands.

## Two presentations

`run_interactive_cli` takes one decision:

```text
sys.stdin.isatty() and CONSOLE.is_terminal  ->  FleetTextualApp
otherwise                                    ->  Rich prompt loop
```

The interactive path validates the Session ID first, opens one
`httpx.Client(base_url=..., timeout=Timeout(300.0, connect=10.0))`, and runs the
Textual app. The 300-second read timeout is a safety net, not the liveness
mechanism: the API sends a `: ping` SSE comment every 15 seconds while the Turn
generator is idle.

The fallback path prints a short banner and loops on `CONSOLE.input("fleet>")`.
It handles commands through the same `handle_command`, and free-form tasks
through the same `_request_turn` and `_turn_events` helpers, but calls
`render_event` per event instead of updating widgets.

### Textual layout

`FleetTextualApp` composes a top gradient rule, a scrolling chat area, a slash
popup, and a bottom chrome block containing the composer, hints, status row, and
shortcut bar.

Each submission mounts a `_UserPromptCard`; each Turn mounts a `_TurnWidget`
containing a meta line, `_StepWidget` rows, the answer, and a footer. Command
output is captured from a Rich console into an ANSI buffer and appended to the
chat, so commands keep using the same `CONSOLE.print` calls in both
presentations.

### Keys

| Key | Action | Notes |
| --- | --- | --- |
| `Enter` | Submit | In the composer; `Shift+Enter`, `Alt+Enter`, or `Ctrl+J` inserts a newline |
| `Tab` | Complete | Command names and supported arguments |
| `Ctrl+O` (`e` while streaming) | Toggle latest REPL cell | Falls back to the last collapsible item |
| `Ctrl+T` (`t`) | Toggle Thinking blocks | Expands all if any are collapsed, else collapses all |
| `Alt+A` (`a`) | Toggle all blocks | Expand-all/collapse-all in the latest Turn |
| `Alt+1` … `Alt+9` (`1`–`9`) | Toggle numbered REPL cell | Index `0` is bootstrap |
| `Ctrl+K` | Cycle mode | `rlm` -> `flex` -> `hybrid`; ignored while a Turn runs |
| `Escape` | Dismiss popup or cancel stream | |
| `Ctrl+C` | Clear input, cancel stream, or exit | Two presses within 2.5 s with no active Turn exit |
| `Ctrl+D` | Exit | Only when idle and the composer is empty |

Clicking a `▸`/`▾` disclosure row toggles the same state. A user toggle sets
`user_toggled` on the item, which stops automatic collapse from overriding the
operator's choice for the rest of that Turn.

## One interactive Turn

```mermaid
sequenceDiagram
    participant U as Operator
    participant A as FleetTextualApp
    participant W as Turn worker thread
    participant T as TurnTracker
    participant API as FastAPI
    U->>A: text + Enter
    A->>A: append history, mount prompt card
    alt slash command
        A->>A: handle_command -> Rich output
    else free-form task
        A->>A: _start_turn_stream(task)
        A->>W: start daemon thread
        W->>API: POST /sessions/{id}/turn (idempotency_key, record_replay)
        API-->>W: SSE data lines
        W->>T: ingest under lock
        W-->>A: call_from_thread(sync widget)
        A-->>U: live card, status line
        opt operator cancels
            U->>A: Esc / Ctrl+C
            A->>W: close response
            API-->>API: cancel on disconnect
        end
        API-->>W: turn_complete / turn_cancelled / error
        W->>T: terminal event, finalize items
        A-->>U: answer panel, budget, trace, persisted notice
    end
```

`_request_turn` is the shared contract: `POST /sessions/{session_id}/turn` with
`{"task": ..., "idempotency_key": uuid4().hex, "record_replay": state.record_replay}`.
A key is created per submission, so retyping a task is a new Turn while a
transport retry of the same submission is not.

Exactly one Turn can be active in a client process. Submitting while
`_turn_active` prints a warning instead of opening a second stream.

## Stream handling and cancellation

`_turn_events` iterates response lines, parses each `data:` line, and ingests the
event into the tracker under a lock. Lines that are not `data:`, invalid JSON,
or missing a dict payload yield `None`, which the caller reports as
"Ignoring malformed SSE event" rather than treating as a Turn outcome.

`_parse_sse_line` merges the envelope with the payload and syncs `SessionState`:
it records `turn_id`, the latest `trace_id`, and the mode reported by
`triage_decision`. The tracker copies `lm_calls`, `sandbox_errors`, and
`submit_rejections` from the terminal event before finalizing running items.

Cancellation is client-driven and honest about what it knows:

- `cancel_active_turn` sets `_cancel_requested` and closes the active response.
  The server requests remote cancellation when the stream disconnects.
- If the stream ends with no terminal event after a cancel, the tracker marks
  running items `cancelled` and the client prints that the server cancels on
  disconnect and to check `/history`.
- If the stream ends with no terminal event and no cancel, items are marked
  `interrupted` and the outcome is labeled unknown, not persisted.
- An HTTP error prints the status and a sanitized `detail`, and finalizes items.

A dropped connection is not evidence that the Turn rolled back. The durable
record is `GET /sessions/{id}/history` and `/turn`.

## Commands

`Command` is a frozen dataclass of usage, help, handler, nested completions, and
category. `COMMANDS` is the single table. `handle_command` splits on the first
space, handles `/exit` and `/quit` through `EXIT_COMMANDS`, resolves `/help`,
and dispatches. Handler exceptions are caught and rendered by type: HTTP status,
other HTTP errors, `OSError`/`ValueError`/`KeyError`/`IndexError`, and
`KeyboardInterrupt`/`EOFError`.

Because help and completion are derived from the table, a command with no entry
cannot appear in one and not the other. `tests/tui/test_tui.py` asserts every
command has help and completion options.

### Session and models

| Command | Behavior |
| --- | --- |
| `/mode [rlm\|flex\|hybrid]` | Read or set execution mode; updates `SessionState.mode` |
| `/config [mode <mode>]` | Non-secret Session settings, models, dataset, and limits, with a structured panel |
| `/settings` | Alias of `/config` |
| `/models [catalog.schema]` | Discover accessible chat services through the Gateway model-services API; defaults to `system.ai` |
| `/model [root\|sub] [model-id\|catalog.schema]` | Numbered picker or explicit model; Enter cancels |
| `/sessions` | List saved Sessions with turn count and update time |

The `/model` picker behaves differently by presentation. In fullscreen mode the
picker stores `pending_model_choice` and the next composer entry is read as a
number; this keeps the interaction inside the app instead of blocking a
`CONSOLE.input` while the UI owns the terminal. In the fallback, `CONSOLE.input`
prompts directly. `apply_model_choice` validates the number, calls
`PUT /sessions/{id}/model`, and updates client state. The server validates
authorization and applies the change at a Turn boundary; busy Sessions reject it.

### Workspace and context

| Command | Behavior |
| --- | --- |
| `/attach <path>` | Upload a local file as an attachment |
| `/files` | List workspace files; refreshes the completion cache |
| `/artifacts` | List generated artifacts |
| `/tree` | Print the workspace tree |
| `/cat <path>` | Read a workspace file as text |
| `/stat <path>` | Show size and SHA-256 |
| `/put <local-path> [workspace-path]` | Write a local file into the workspace |
| `/get <workspace-path> [local-path]` | Download a workspace file |
| `/rm <path>` | Delete a workspace file and clear it from context if selected |
| `/context <path>\|clear` | Select the input file for subsequent Turns |

Paths are percent-encoded with `safe="/"` before being placed in URL paths.

### Skills and memory

| Command | Behavior |
| --- | --- |
| `/skills` | Render the Session Skills catalog; XML entries become readable lines when parseable |
| `/skills pull` | Export Skills to `.fleet/skills/` |
| `/skills push` | Synchronize local Skills to the server |
| `/memory [query]` | List saved memories with kind, ID, and review status |

`.agents/skills/` is developer guidance and is never a user Skill source.

### Evaluation and traces

| Command | Behavior |
| --- | --- |
| `/history` | Print saved Turns with route and trace IDs; updates last Turn and trace IDs |
| `/trace` | Print the most recent persisted trace ID from history, or say none exists |
| `/turn [turn-id]` | Print durable status, update time, route, trace, answer, or error |
| `/replay [on\|off]` | Toggle bounded replay snapshot capture for subsequent submissions |
| `/optimize [args]` | Run `fleet optimize --session <id>` in a subprocess |

`/replay` is a client-side flag, off by default. It is sent as `record_replay`
with each new Turn; the server decides what bounded capture means. It does not
backfill earlier Turns.

`/optimize` passes extra arguments through `shlex.split`. It rejects a
`--mlflow` value that differs from the Session's backend, clears inherited
MLflow tracking variables, applies the Session's MLflow environment, and in
fullscreen mode captures the subprocess output into a panel.

`/help` groups the table into Session & Models, Workspace & Context, Skills &
Memory, and Evaluation & Traces, then lists shortcuts. `/exit` and `/quit` end
the loop.

## Completion

`_SessionCompleter` wraps a `NestedCompleter` built from
`completion_options()`. It handles three argument shapes:

- `/attach` and `/put` complete local files via `PathCompleter(expanduser=True)`.
- `/cat`, `/stat`, `/get`, `/rm`, and `/context` complete cached workspace files;
  `/context` also offers `clear`.
- Everything else falls through to the nested command and argument options.

Only input whose stripped text begins with `/` is completed, so free-form task
text is never rewritten.

## Rendering rules

The tracker stores `CollapsibleItem` objects of kind `repl`, `thinking`, or
`tool`. Each carries an agent label, depth, status, duration, summary, and the
payload needed to expand it. Child agents get stable labels such as
`child#1 [a1b2]` and are indented by depth, which keeps delegation readable
without pretending parallel work is sequential.

Specific rules:

- **No private chain-of-thought.** Routing panels show the mode, route, an
  override reason, a confidence, and a server-supplied factual decision summary
  labeled "not private reasoning". Reasoning text appears only when the server
  includes a `reasoning` field on `lm_end`, as its own collapsed Thinking block.
- **Activity is factual.** The status line names the current phase, the active
  module or model, the running Python cell index, the child-agent count, or the
  sandbox lifecycle state. Counters come from `budget_update` and the terminal
  event.
- **Python panels distinguish bootstrap from task code.** `repl_code` with
  `phase=bootstrap` is titled "Bootstrap", summarized as "DSPy namespace setup",
  and starts collapsed; the fallback prints one dim line. Task code is titled
  "Python", shows the source with line numbers, starts expanded while running,
  and collapses to a one-line summary when it finishes cleanly. Failed cells stay
  expanded unless the operator toggled them.
- **Previews are bounded and redacted.** The API redacts sensitive keys and
  labeled credentials before events are emitted; the client further limits tool
  payload formatting to 4000 characters, code to 20000 characters, and output to
  the last 20000 characters. DSPy predictor payloads that carry no user-visible
  evidence are omitted entirely. Redaction is best-effort, not a guarantee for
  unlabeled secrets in free text.
- **Output and value are separate.** A Python cell keeps stdout, stderr, and the
  expression `value`; the fallback appends a `Return value:` line.
- **The answer is literal.** The answer panel preserves line breaks and does not
  interpret markup. A `learned_skill_note` gets its own panel because it is not
  part of the answer.
- **Truthful terminal states.** `turn_complete` prints route, answer, artifacts,
  trace ID, and "Turn persisted to Session history." only after the server
  reports the commit. `turn_cancelled` and `error` never masquerade as success.
- **Unknown stays unknown.** A stream that ends without a terminal event is
  labeled unknown and points at `/history` before a retry.

## Entry points for modification

| Change | Where |
| --- | --- |
| Add a command | `COMMANDS` in `src/fleet_rlm/tui/commands.py`; include a category and completions |
| Change help text | `help_text` in `src/fleet_rlm/tui/commands.py` |
| Change completion behavior | `_SessionCompleter` and `_completer` in `src/fleet_rlm/tui/app.py` |
| Change event-to-item mapping | `TurnTracker.ingest` in `src/fleet_rlm/tui/render.py` |
| Change a card's appearance | `_StepWidget.render` and `_TurnWidget.compose` in `src/fleet_rlm/tui/app.py` |
| Change shortcuts or cancellation | `BINDINGS` and `action_*` methods in `FleetTextualApp` |
| Change fallback output | `render_event` in `src/fleet_rlm/tui/render.py` |

## Key source files

| File | Lines | Contents |
| --- | --- | --- |
| `src/fleet_rlm/tui/app.py` | 1281 | `FleetTextualApp`, `_PromptInput`, `_StepWidget`, `_TurnWidget`, SSE worker, Rich fallback |
| `src/fleet_rlm/tui/commands.py` | 644 | `SessionState`, `Context`, `Command`, `COMMANDS`, handlers, help, completion options |
| `src/fleet_rlm/tui/render.py` | 833 | `TurnTracker`, `CollapsibleItem`, `render_event`, terminal renderables |
| `tests/tui/test_tui.py` | test suite | Completion, command, tracker, streaming, cancellation, and Textual pilot tests |
| `docs/reference/cli.md` | reference | Operator-level description of interaction and commands |

## Related

- [Terminal client](systems--terminal-client)
- [CLI and launcher](systems--terminal-client--cli-launcher)
- [SSE streaming](api--sse-streaming)
- [API endpoints](api--endpoints)
- [Turn pipeline](systems--engine--turn-pipeline)
- [CLI reference](reference--cli)
- [Logging](how-to-monitor--logging)
