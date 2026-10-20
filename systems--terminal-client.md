# Terminal client

Active contributors: Zachary Bensalem

## Purpose

The terminal client is the operator-facing half of Fleet RLM Lite. It holds no
model, sandbox, or persistence logic. It opens one HTTP connection to the FastAPI
server, streams a Turn's server-sent events, and renders them as a live,
inspectable transcript. The server owns routing, execution, and history; the
client owns presentation, slash commands, and local interaction state.

The client ships in two presentations that share the same event parser and the
same command table:

- A fullscreen Textual application with a docked composer, per-Turn cards, and
  collapsible Python, tool, and Thinking blocks.
- A Rich line-oriented loop for non-TTY environments such as pipes, CI logs, or
  a captured session. It prints the same stream as sequential panels.

## Directory layout

| Path | Responsibility |
| --- | --- |
| `src/fleet_rlm/cli.py` | `fleet` argument parser and command dispatch |
| `src/fleet_rlm/launcher.py` | Start, verify, reuse, and stop the API and local MLflow |
| `src/fleet_rlm/tui/app.py` | Textual app, prompt loop, SSE reader, Turn worker |
| `src/fleet_rlm/tui/commands.py` | Slash-command table, handlers, help, completion |
| `src/fleet_rlm/tui/render.py` | `TurnTracker`, collapsible items, event rendering |
| `tests/tui/test_tui.py` | Offline client, tracker, completion, and Textual pilot tests |

## How it works

```mermaid
graph TD
    CLI["fleet cli<br/>src/fleet_rlm/cli.py"] --> L["plan_launch / running_services<br/>src/fleet_rlm/launcher.py"]
    L -->|"starts or reuses"| API["FastAPI server<br/>src/fleet_rlm/api/app.py"]
    L --> UI["run_interactive_cli<br/>src/fleet_rlm/tui/app.py"]
    UI -->|"TTY"| T["FleetTextualApp<br/>Turn cards"]
    UI -->|"non-TTY"| R["Rich loop<br/>render_event"]
    T --> C["COMMANDS<br/>src/fleet_rlm/tui/commands.py"]
    R --> C
    T --> RD["TurnTracker<br/>src/fleet_rlm/tui/render.py"]
    R --> RD
    C -->|"httpx JSON"| API
    T -->|"SSE POST /sessions/{id}/turn"| API
    RD -->|"SSE events"| API
```

One interactive submission follows the same path in both presentations. The
client posts a task with a fresh idempotency key, reads `data:` lines from the
streaming response, merges each event envelope with its payload, and updates a
single `TurnTracker`. The tracker is the only object that decides what is
visible, which cell is expanded, and when the Turn has reached a terminal event.

```mermaid
sequenceDiagram
    participant U as Operator
    participant A as FleetTextualApp
    participant T as TurnTracker
    participant S as FastAPI
    participant E as Engine
    U->>A: Enter task + Enter
    A->>A: mount user prompt card
    A->>S: POST /sessions/{id}/turn (task, idempotency_key, record_replay)
    S->>E: run Turn
    E-->>S: triage_decision, repl_code, repl_output, budget_update
    S-->>A: SSE events (version, seq, payload)
    A->>T: ingest(event)
    T-->>A: collapsible items + status line
    A-->>U: live Turn card
    E-->>S: turn_complete / turn_cancelled / error
    S-->>A: terminal event
    A->>T: ingest(terminal)
    T-->>A: final answer panel + persisted notice
```

## Key abstractions

| Abstraction | Where | Role |
| --- | --- | --- |
| `SessionState` | `src/fleet_rlm/tui/commands.py` | Client-side mode, root/sub model, context path, replay flag, last Turn and trace IDs, cached workspace files, fullscreen flag, pending model picker |
| `Context` | `src/fleet_rlm/tui/commands.py` | Frozen bundle of `httpx.Client`, Session ID, and `SessionState`; supplies percent-encoded Session paths and checked `get`/`put`/`post`/`delete` |
| `Command` | `src/fleet_rlm/tui/commands.py` | One slash command: usage, help, handler, nested completion options, category |
| `TurnTracker` | `src/fleet_rlm/tui/render.py` | Collects one Turn's events, tracks route, phase, budget, tokens, timing, child agents, and collapsible items |
| `CollapsibleItem` | `src/fleet_rlm/tui/render.py` | One REPL cell, Thinking block, or tool call with status, summary, code, output, and expansion state |
| `ManagedProcess` | `src/fleet_rlm/launcher.py` | One owned subprocess with its own session, log file, readiness wait, and group stop |
| SSE envelope | `src/fleet_rlm/api/events.py` | `version`, `session_id`, `turn_id`, `seq`, `timestamp`, and a typed `payload` |

Event types the client understands include `turn_status`, `triage_decision`,
`skill_selection`, `module_start`/`module_end`, `lm_start`/`lm_end`,
`tool_start`/`tool_end`, `repl_code`/`repl_output`, `budget_update`,
`ungrounded_submit`, `learned_note_warning`, `agent_spawn`/`agent_result`,
the `sandbox_*` lifecycle events, `orphan_deleted`, `cancellation_requested`,
and the terminal trio `turn_complete`, `turn_cancelled`, and `error`. Unknown
event types are ignored rather than crashing the render loop.

## Integration points

- The client is a pure HTTP consumer. Every route it calls is documented in
  [API endpoints](api--endpoints); the streaming contract is in
  [SSE streaming](api--sse-streaming).
- The Turn lifecycle behind the stream is described in
  [Turn pipeline](systems--engine--turn-pipeline).
- `fleet cli` couples process supervision to client lifetime; that boundary is
  covered in [CLI and launcher](systems--terminal-client--cli-launcher).
- Rendering, keys, and commands are covered in [TUI and commands](systems--terminal-client--tui-and-commands).
- Full flag and command reference lives in [CLI reference](reference--cli).
  This section explains behavior and does not repeat every option.

## Entry points for modification

| Change | Start here |
| --- | --- |
| Add or change a slash command | `COMMANDS` in `src/fleet_rlm/tui/commands.py`; add a `Command` entry with a category so `/help` and completion pick it up |
| Change what an event looks like | `TurnTracker.ingest` and `render_event` in `src/fleet_rlm/tui/render.py`, then `_StepWidget`/`_TurnWidget` in `src/fleet_rlm/tui/app.py` |
| Change a key binding | `BINDINGS` in `FleetTextualApp` plus the matching `action_*` method |
| Change client HTTP behavior | `_request_turn` and `_turn_events` in `src/fleet_rlm/tui/app.py`; keep idempotency and cancellation semantics |
| Change startup or shutdown | `plan_launch` and `running_services` in `src/fleet_rlm/launcher.py` |
| Add a CLI mode | `main` in `src/fleet_rlm/cli.py`; add the subparser and route dispatch after settings resolution |

## Key source files

| File | Lines | Contents |
| --- | --- | --- |
| `src/fleet_rlm/cli.py` | 457 | Argument parsing, MLflow backend selection, loopback guard, command dispatch |
| `src/fleet_rlm/launcher.py` | 290 | Launch planning, destination verification, managed subprocesses, readiness, shutdown |
| `src/fleet_rlm/tui/app.py` | 1281 | Textual app, composer, Turn worker, shortcuts, Rich fallback loop |
| `src/fleet_rlm/tui/commands.py` | 644 | Session state, command context, handlers, help text, completion |
| `src/fleet_rlm/tui/render.py` | 833 | Event ingestion, collapsible model, Rich rendering |
| `tests/tui/test_tui.py` | test suite | Offline coverage for commands, tracker, streaming, cancellation, and Textual pilot flows |

## Related

- [Architecture](overview--architecture)
- [Getting started](overview--getting-started)
- [CLI and launcher](systems--terminal-client--cli-launcher)
- [TUI and commands](systems--terminal-client--tui-and-commands)
- [API endpoints](api--endpoints)
- [SSE streaming](api--sse-streaming)
- [Turn pipeline](systems--engine--turn-pipeline)
- [CLI reference](reference--cli)
