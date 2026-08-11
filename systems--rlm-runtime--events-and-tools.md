# Runtime events and tools
Active contributors: Zachary BENSALEM

The RLM runtime keeps execution evidence transport-neutral. The closed event
vocabulary is defined in
`src/fleet_rlm/rlm/events.py`;
`src/fleet_rlm/api/sse.py`
is the only module that projects those events into the public AI SDK UI v1
stream. Durable replay uses committed `AssistantPart` values, not captured
SSE frames.

## Event envelope and categories

`EventRecorder` wraps each immutable detail in a `RuntimeEvent` containing
schema version, event ID, Run and Session IDs, a UTC timestamp, and a strictly
increasing sequence. One recorder permits one terminal detail only; any detail
after `run.completed`, `run.failed`, `run.cancelled`, or `run.timed_out` is a
sequence error.

The v1 details group into:

| Group | Details |
| --- | --- |
| Run and lifecycle | `run.started`, `status`, warnings, `usage`, terminal details |
| RLM action evidence | `step.started`, `rlm.reasoning`, `rlm.code`, `rlm.output`, `step.finished` |
| Host capability evidence | `tool.started`, `tool.completed`, `tool.failed`, `skill.activated`, `skill.loaded`, `attachment.read`, `artifact.created` |
| Result projection | `structured.result`, `text.delta`, `text.completed` |

`RLMRunner` begins with `run.started` and an execution status, drains
preparation notices, then records action and Tool observations. It intentionally
does not emit the terminal event: Run lifecycle and stream coordination own
terminal ordering and commit settlement.

## Observation pipeline

```mermaid
flowchart TD
    A["DSPy action callback"] --> Q["RLMReasoning"]
    B["Daytona interpreter"] --> C["StepStarted / RLMCode / RLMOutput / StepFinished"]
    D["Observed host Tool"] --> T["ToolStarted / Completed / Failed"]
    Q --> L["Run-local observation details"]
    C --> L
    T --> L
    P["Prediction.trajectory"] --> N["strict normalization"]
    N --> X["trajectory reconciliation"]
    L --> X
    X --> E["RuntimeEvent recorder"]
    E --> S["SSE projection"]
    S --> U["pi-tui live projection"]
```

Reasoning is observed from DSPy's native action callback. Interpreter code and
output are observed at the execution boundary, where the runtime can preserve
step identity and output stream IDs. A completed trajectory is authoritative
for the final reasoning/code/output text, but it is used to fill gaps or
replace corrections rather than blindly re-emitting every row.

For each canonical trajectory step, the reconciliation in
`src/fleet_rlm/rlm/runner.py`
projects `StepStarted`, reasoning, code, output, and `StepFinished`. Matching
live payloads retain their position and stable stream identity while adopting
canonical final flags. A true correction emits one replacement so the TUI can
upsert it. Setup execution before DSPy's first action is aligned by matching
public text and does not create a duplicate action card.

Public text is bounded with the configured RLM output cap. The completed
trajectory is normalized without mutating the DSPy `Prediction`; the same
normalized details become the execution evidence retained in the
`RLMOutcome`.

## Tool event views

Host Tools are wrapped afresh by
`src/fleet_rlm/rlm/tool_observer.py`.
The wrapper preserves the source Tool's function semantics and metadata, but
uses a permissive outer DSPy schema so Fleet's validator remains the single
event-producing validation boundary.

Each call gets a UUID correlation ID and follows this lifecycle:

1. Check Run authority.
2. Bind Python arguments and defaults.
3. Emit `tool.started` with the Tool's `ToolEventView` projection.
4. Validate against the source Tool contract.
5. Execute synchronously.
6. Emit `tool.completed` with the bounded output projection, or
   `tool.failed` with a closed public message.

`ToolEventView.metadata_only()` is the fail-closed default: it reveals no
arguments or result body. A host capability may opt into small allowlisted
projections, such as recursive call count and prompt length. Projection
exceptions fail closed to `{}` without changing the Tool result. Raw provider
errors, paths, credentials, and private Tool bodies do not become Runtime
Event values.

## Per-Run guards

`RunToolGuards` combines two independent safeguards:

- `ToolProgressGuard` fingerprints Tool name, arguments, and result privately.
  The first identical consecutive repeat emits a bounded warning. Unless the
  view explicitly allows repeats, the wrapper closes the observation with
  `tool.failed` and raises `RunNoProgressError`.
- `RunIntegrityLedger` tracks required workspace or project targets extracted
  from the request. A failed required mutation stays unresolved until the same
  target is successfully repaired and, for writes, verified by a matching
  read-back. Delete and edit operations settle their target on successful
  atomic mutation. An unresolved target makes the runner fail before the
  outcome can be committed.

Authorization is checked before Tool execution and recursive child allocation.
An unauthorized call emits a started/failed pair but does not invoke host
logic. Async host Tools are rejected because the DSPy interpreter bridge is
synchronous.

## Boundaries after execution

`src/fleet_rlm/api/sse.py`
validates and serializes public UI chunks. The maintained client validates the
same stream in
`tools/fleet-tui/src/fleet-turn-stream.ts`
and projects it in
`tools/fleet-tui/src/tui/projection.ts`.
The durable projection is separate:
`src/fleet_rlm/sessions/assistant_parts.py`
and `committed_turn.py` define replayable content after commit.

Focused tests:

- `tests/unit/backend/test_runtime_events.py`
- `tests/unit/backend/rlm/test_trajectory_projection.py`
- `tests/unit/backend/rlm/test_tool_observer.py`
- `tests/unit/backend/rlm/test_tool_guards.py`
