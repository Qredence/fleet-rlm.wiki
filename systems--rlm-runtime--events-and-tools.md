# Events and tools
Active contributors: Zachary BENSALEM


The runtime emits transport-neutral `RuntimeEvent` records and observes host tools through fresh wrapped `dspy.Tool` objects. Nothing in `src/fleet_rlm/rlm/` knows about SSE or the terminal client. Only `src/fleet_rlm/api/sse.py` projects the public AI SDK UI v1 stream, and `src/fleet_rlm/api/ui_stream.py` owns the typed live chunk union. The interpreter boundary and wrapped Tools are the live observation sources; the completed native trajectory is used only to fill observation gaps.

## Purpose

- Deliver one closed, ordered, immutable `RuntimeEvent` stream per Run with exactly one terminal detail.
- Expose host-tool activity as bounded, allowlisted event views; Tools without a view expose no arguments or results.
- Redact provider noise, credentials, paths, and prompt dumps before anything reaches a client.
- Guard host-tool integrity (required workspace writes) and forward progress (repeated identical calls).

## Directory layout

```
src/fleet_rlm/rlm/
├── events.py                 # RuntimeEvent envelope, detail records, EventRecorder
├── tool_observer.py          # observed dspy.Tool wrappers and event views
├── tool_guards.py            # workspace integrity ledger, no-progress guard
├── sanitize.py               # public-safe redaction and declared-output validation
├── trajectory_projection.py  # gap-filling from the canonical trajectory
└── outcome.py                # RLMOutcome with durable execution details
```

## Key abstractions

| Type | File | Description |
| --- | --- | --- |
| `RuntimeEvent` / `EventRecorder` | `src/fleet_rlm/rlm/events.py` | Ordered immutable delivery envelope with one terminal detail |
| `ToolEventView` | `src/fleet_rlm/rlm/tool_observer.py` | Fail-closed projection of tool arguments/results |
| `observe_tool` | `src/fleet_rlm/rlm/tool_observer.py` | Wraps a host `dspy.Tool` into an observed Tool |
| `RunToolGuards` | `src/fleet_rlm/rlm/tool_guards.py` | Integrity ledger plus forward-progress guard |
| `sanitize_public_error` | `src/fleet_rlm/rlm/sanitize.py` | Closed client-safe failure message |
| `validate_declared_public_value` | `src/fleet_rlm/rlm/sanitize.py` | Fail-closed check on declared outputs, never transforms them |
| `reconcile_trajectory` | `src/fleet_rlm/rlm/trajectory_projection.py` | Merges canonical trajectory into live details |

## RuntimeEvent envelope

`src/fleet_rlm/rlm/events.py` defines `RuntimeEvent` as an immutable envelope: `schema_version=1`, `event_id`, `run_id`, `session_id`, `sequence`, `timestamp`, and one closed `detail`. `EventRecorder` assigns strictly increasing sequence numbers and rejects any detail after a terminal one.

Detail kinds include:

- Run lifecycle: `RunStarted`, `RunCompleted`, `RunFailed`, `RunCancelled`, `RunTimedOut`
- Status and steps: `Status`, `StepStarted`, `StepFinished`
- RLM activity: `RLMReasoning`, `RLMCode`, `RLMOutput` (delta or final)
- Tools: `ToolStarted`, `ToolCompleted`, `ToolFailed`
- Capabilities: `SkillActivated`, `SkillLoaded`, `AttachmentRead`, `WarningEvent`
- Results: `ArtifactCreated`, `Usage`, `StructuredResult`, `TextDelta`, `TextCompleted`

`RunFailed.message` is a closed literal (`RunFailedMessage`): "Turn failed", "Turn output is invalid", "Turn output is too large", "Turn could not be prepared", "Turn could not be committed". `Usage` re-validates through `validate_rlm_usage` so an invalid shape fails at construction, and every event value is frozen to JSON-compatible primitives.

```mermaid
graph TD
    INT[Interpreter<br/>src/fleet_rlm/daytona/interpreter.py] -->|StepStarted, RLMCode, RLMOutput| RUN[RLMRunner<br/>src/fleet_rlm/rlm/runner.py]
    OBS[observed Tools<br/>src/fleet_rlm/rlm/tool_observer.py] -->|ToolStarted / Completed / Failed| RUN
    CAP[PreparedCapabilities<br/>skills, attachments, warnings] --> RUN
    RUN -->|details| RELAY[_DetailRelay<br/>bounded, 1024 ordinary events]
    RELAY --> REC[EventRecorder<br/>src/fleet_rlm/rlm/events.py]
    REC --> EV[RuntimeEvent<br/>src/fleet_rlm/rlm/events.py]
    EV --> SSE[src/fleet_rlm/api/sse.py public stream]
    EV --> TUI[pi-tui client<br/>tools/fleet-tui]
    REC -->|durable details| OUT[RLMOutcome.execution_details]
    OUT --> PERSIST[Turn commit / replay]
```

The runner caps ordinary detail events at 1024 per Run (`_DetailRelay`), while step and tool lifecycle events always pass through because they are durable protocol signals. When the cap overflows, a `WarningEvent` is emitted.

## Tool observation

`src/fleet_rlm/rlm/tool_observer.py` wraps every host tool with `observe_tool`. The returned `dspy.Tool` keeps an intentionally permissive outer schema, so DSPy's own validation never fires before Fleet's wrapped validator; that validator is the single point that reports invalid arguments as public `ToolStarted`/`ToolFailed` events.

Each tool carries a `ToolEventView` (in `src/fleet_rlm/rlm/tool_observer.py`), a fail-closed projection:

- `input_projection` and `output_projection` map raw arguments/results to bounded JSON, or return empty values when not provided.
- `metadata_only()` is the default: no arguments and no results are exposed.
- An optional `after_result` hook (used for `load_skill`) drains capability details after a tool returns.
- An authorization fence checks `RunAuthority.revoked` before each call and rejects with a closed failure once the Turn is no longer authorized.
- Async host tools are rejected inside the synchronous interpreter bridge.

## Tool guards

`src/fleet_rlm/rlm/tool_guards.py` adds per-Run safeguards:

- `RunIntegrityLedger` extracts explicit workspace/project file targets from the user request text (`workspace_obligations`) and keeps failed required mutations unresolved until repaired in place. The read-back verifies a recorded write checksum; successful delete/edit tools settle the obligation atomically. `RunIntegrityFailureError` terminates the Turn if obligations remain unresolved.
- `ToolProgressGuard` fingerprints `(tool, arguments, result)`. An identical consecutive call emits one bounded `tool_no_progress` warning and fails the Turn through `RunNoProgressError` on that same repeat, unless the tool's view opts into repeated calls. The interpreter-level rule is gentler (one repair first); see [Interpreter contract](systems--rlm-runtime--interpreter-contract).

## Sanitization

`src/fleet_rlm/rlm/sanitize.py` owns closed public messages:

- `sanitize_public_error` prefers typed `public_message`/`status` attributes and otherwise redacts bearer tokens, `sk-` keys, secret assignments, DSNs, host paths, and prompt-dump fragments, capping output at 240 characters and collapsing stack traces to "Turn failed".
- `sanitize_public_text` bounds and redacts model-authored text for public detail.
- `truncate_public_text` bounds explicit product text without content rewriting.
- `truncate_head_tail` bounds large sandbox output for the RLM code-repair loop; it deliberately does not redact because that text must stay semantically intact.
- `validate_declared_public_value` fails closed on declared outputs that contain credential assignments, bearer tokens, connection strings, private host paths, stack dumps, or system-prompt dumps. It never transforms the value: callers either keep the accepted output exactly or reject the Turn.

Provider failures never reach clients as raw text. `RLMRunner._public_failure_message` maps `PredictionOutputError`, `RunTerminalError`, and `AdapterParseError` to fixed public strings; anything else is "Turn failed".

## Integration points

- The [Turn pipeline](systems--turn-pipeline) consumes `RLMOutcome.execution_details` for the durable commit and replays committed turns as events with `delivery="replay"`.
- `src/fleet_rlm/api/sse.py` is the only transport projector; the runtime never formats frames itself.
- Tool event views are registered per Tool in `RLMExecutionSpec.tool_event_views` (see `src/fleet_rlm/rlm/context.py`), composed by the [Daytona runtime](systems--daytona-runtime).
- The interpreter and observed Tools are the live observation sources, as described in [Interpreter contract](systems--rlm-runtime--interpreter-contract).

## Entry points for modification

- Add a public observation kind: `src/fleet_rlm/rlm/events.py`, then the SSE projector in `src/fleet_rlm/api/sse.py`.
- Change what a Tool exposes: `ToolEventView` in `src/fleet_rlm/rlm/tool_observer.py`.
- Change workspace obligations or the no-progress rule: `src/fleet_rlm/rlm/tool_guards.py`.
- Tighten or loosen redaction: `src/fleet_rlm/rlm/sanitize.py`.

## Key source files

| File | Role |
| --- | --- |
| `src/fleet_rlm/rlm/events.py` | RuntimeEvent envelope, detail records, EventRecorder |
| `src/fleet_rlm/rlm/tool_observer.py` | Observed Tool wrappers and fail-closed event views |
| `src/fleet_rlm/rlm/tool_guards.py` | Workspace integrity ledger and no-progress guard |
| `src/fleet_rlm/rlm/sanitize.py` | Public-safe redaction and declared-output validation |
| `src/fleet_rlm/rlm/trajectory_projection.py` | Fills observation gaps from the canonical trajectory |
| `src/fleet_rlm/rlm/outcome.py` | `RLMOutcome` with durable execution details |
| `src/fleet_rlm/api/sse.py` | The only transport projector for the public stream |

Related: [Interpreter contract](systems--rlm-runtime--interpreter-contract), [DSPy contract](systems--rlm-runtime--dspy-contract), [RLM runtime overview](systems--rlm-runtime).
