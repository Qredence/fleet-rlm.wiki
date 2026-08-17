# Events and tools

Active contributors: Zachary BENSALEM, Zochory

## Purpose

The files covered here own everything that flows out of a running RLM besides the final prediction: the closed `RuntimeEvent` vocabulary (`src/fleet_rlm/rlm/events.py`), per-Run tool integrity and no-progress guards (`src/fleet_rlm/rlm/tool_guards.py`), the observation wrapper around host tools (`src/fleet_rlm/rlm/tool_observer.py`), trajectory reconciliation against live observations (`src/fleet_rlm/rlm/trajectory_projection.py`), public-safe redaction (`src/fleet_rlm/rlm/sanitize.py`), and content-free delegation metrics (`src/fleet_rlm/rlm/delegation_metrics.py`). Tools themselves are constructed during preparation and arrive in an `RLMExecutionSpec`. For how preparation assembles that spec, see [Turn pipeline](systems--turn-pipeline).

## Directory layout

```
src/fleet_rlm/rlm/
├── events.py                 # RuntimeEvent vocabulary, EventRecorder, terminal guard
├── tool_guards.py            # RunIntegrityLedger, ToolProgressGuard, workspace_obligations
├── tool_observer.py          # observe_tool, ToolEventView, _ToolTrace
├── trajectory_projection.py  # reconcile_trajectory, trajectory_details, has_reasoning
├── sanitize.py               # sanitize_public_error/text, truncate_public_text, validate_declared_public_value
└── delegation_metrics.py     # DelegationMetrics, DelegationMetricsSnapshot, normalize_lm_token_usage
```

## Key abstractions

| Type / function | File | One-line description |
|---|---|---|
| `RuntimeEvent` / `RuntimeEventDetail` | `src/fleet_rlm/rlm/events.py` | Immutable delivery envelope and the closed union of 23 detail dataclasses |
| `EventRecorder` | `src/fleet_rlm/rlm/events.py` | Assigns `schema_version`, uuid, increasing sequence, and UTC timestamp; refuses any detail after one terminal |
| `RunToolGuards` | `src/fleet_rlm/rlm/tool_guards.py` | Bundles the integrity ledger and progress guard used by the runner |
| `RunIntegrityLedger` | `src/fleet_rlm/rlm/tool_guards.py` | Tracks required workspace targets; failed mutations stay unresolved until repaired |
| `ToolProgressGuard` | `src/fleet_rlm/rlm/tool_guards.py` | Emits one bounded warning for an identical consecutive host-tool call |
| `observe_tool()` | `src/fleet_rlm/rlm/tool_observer.py` | Returns a fresh `dspy.Tool` whose wrapped func validates, traces, guards, and emits public events |
| `ToolEventView` | `src/fleet_rlm/rlm/tool_observer.py` | Host-owned, fail-closed public projection of one tool's input/output; default is metadata-only |
| `reconcile_trajectory()` | `src/fleet_rlm/rlm/trajectory_projection.py` | Merges the completed native trajectory into live details, filling gaps and upserting corrections |
| `truncate_public_text()` / `sanitize_public_text()` | `src/fleet_rlm/rlm/sanitize.py` | Bound model-authored text; the sanitizer also redacts credential and path shapes |
| `validate_declared_public_value()` | `src/fleet_rlm/rlm/sanitize.py` | Fails closed when a declared output contains private material; never rewrites |
| `DelegationMetrics` | `src/fleet_rlm/rlm/delegation_metrics.py` | Lock-guarded counters keyed by (role, recursive depth); no content retained |

## How it works

### Event pipeline

```mermaid
graph TD
    interp[Interpreter boundary] --> relay[_DetailRelay]
    tools[Observed tools] --> relay
    cb[_RLMReasoningCallback] --> relay
    relay --> monitor[_WorkerMonitor]
    caps[Capability drains] --> obs[_ObservationBuffer]
    monitor --> obs
    obs --> rec[EventRecorder]
    rec --> sse[SSE / TUI projection]
    pred[Prediction.trajectory] --> recon[reconcile_trajectory]
    obs --> recon
    recon --> rec
```

`_DetailRelay` in `src/fleet_rlm/rlm/runner.py` is a bounded queue (1024 ordinary details). Step and tool lifecycle details (`StepStarted`, `StepFinished`, `ToolStarted`, `ToolCompleted`, `ToolFailed`) plus skill activations bypass the cap because they are durable protocol signals; when the ordinary cap overflows the runner emits one `WarningEvent("some detailed execution events were omitted")`. `EventRecorder.record()` in `src/fleet_rlm/rlm/events.py` freezes allowlisted JSON values, numbers events strictly from the Run's start sequence, and raises `EventSequenceError` on anything after a terminal detail (`RunCompleted`, `RunFailed`, `RunCancelled`, `RunTimedOut`).

### Observed tools

`observe_tool()` in `src/fleet_rlm/rlm/tool_observer.py` wraps each host `dspy.Tool` without changing DSPy internals. The returned tool advertises permissive `Any` argument schemas so DSPy's outer normalization never pre-empts Fleet's own validation; inside the wrapper, the original signature binds positional/keyword args into a dict, a validation-only replica tool re-checks them, and only then does the real func run. Each call emits `ToolStarted` with the projected input and `ToolCompleted` or `ToolFailed` with the projected output or a closed error string ("Tool arguments are invalid" / "Tool failed" / a tool's own `public_message`). Async host tools are rejected explicitly with `TypeError("async host tools are not supported inside the synchronous interpreter bridge")`. Every started call also opens a fail-soft MLflow `tool.<name>` span.

Two guards see every completed or failed call:

- `RunIntegrityLedger` in `src/fleet_rlm/rlm/tool_guards.py` — `workspace_obligations()` extracts explicit file targets from request text; a failed write/append/delete/edit marks the target unresolved, and only a verified repair clears it (writes are confirmed by a matching read-back checksum; deletes and edits settle atomically). At Turn success the runner checks `guards.integrity.unresolved` and raises `RunIntegrityFailureError` when a required update never landed.
- `ToolProgressGuard` — fingerprints (tool, arguments, result); one identical repeat emits a bounded `WarningEvent` with code `tool_no_progress`, and a second consecutive identical call closes the tool observation first (the durable Turn detail policy rejects an unterminated `ToolStarted`, per RC-2) then raises `RunNoProgressError`.

### Trajectory reconciliation

Live observation races the interpreter: a `load_skill` follows its result, reasoning can publish before the step's `StepStarted`, and a setup capsule may consume a step number before DSPy's first action. `reconcile_trajectory()` in `src/fleet_rlm/rlm/trajectory_projection.py` fixes this after completion. For each normalized `TrajectoryStep` it builds the canonical step details (`StepStarted`, `RLMReasoning`, `RLMCode`, `RLMOutput`, `StepFinished` with `FINAL:` output masked to `PUBLIC_FINAL_OUTPUT_LABEL`), then:

- step brackets missing entirely: append and emit the whole canonical block;
- identical public payload (type, step, stream id, concatenated delta text): upsert canonical flags into the durable row without re-emitting;
- differing same-step detail: replace in place and re-emit so the TUI upserts the same stream instead of appending a duplicate;
- payload match across steps (setup consumed a step): align to the real live step number.

`_prediction_events` in `src/fleet_rlm/rlm/runner.py` emits exactly the reconciled delta so the live stream and the durable record converge on the same canonical sequence.

### Tool construction in preparation

Runtime execution uses a typed `RLMExecutionSpec` (`src/fleet_rlm/rlm/context.py`) containing explicit host-owned `dspy.Tool` objects, their `tool_event_views`, the output schema id/version, and workspace capability metadata. Preparation builds that spec (workspace, project, memory, attachment, skill, history, and URL tools); the runner never constructs tools itself, it only wraps spec tools with `observe_tool()` using `RunToolGuards(required_targets=workspace_obligations(request))` and the per-tool `ToolEventView`, defaulting to `ToolEventView.metadata_only()`. Tools without an explicit view expose no arguments or results publicly.

## Integration points

- SSE / TUI: `api/sse.py` is the only owner of the public AI SDK UI v1 projection of these events; the canonical vocabulary mapping is covered in [Canonical event vocabulary](primitives--runtime-events).
- Recursive child calls emit `Status("recursive", ...)` progress through the same relay and record metrics in the shared `DelegationMetrics`; see [Recursive calls](systems--rlm-runtime--recursive-calls).
- MLflow spans for tools come from `fleet_rlm.observability.turn_tracing`; see [Observability](systems--observability).

## Entry points for modification

- Add an event kind: extend the union and `RUNTIME_DETAIL_TYPES` in `src/fleet_rlm/rlm/events.py`, then adapt SSE and TUI projections.
- Expose more of a tool's payload publicly: give that tool a specific `ToolEventView` in preparation; do not loosen `metadata_only()`.
- Change the no-progress policy: `ToolProgressGuard` in `src/fleet_rlm/rlm/tool_guards.py`.
- Change reconciliation semantics: `src/fleet_rlm/rlm/trajectory_projection.py`.

## Key source files

| File | Why it matters |
|---|---|
| `src/fleet_rlm/rlm/events.py` | Closed event vocabulary and sequencing guarantees |
| `src/fleet_rlm/rlm/tool_observer.py` | Validation, tracing, and public projection around every host tool |
| `src/fleet_rlm/rlm/tool_guards.py` | Workspace integrity ledger and progress guard |
| `src/fleet_rlm/rlm/trajectory_projection.py` | Canonical trajectory merge after completion |
| `src/fleet_rlm/rlm/sanitize.py` | All public-text redaction and declared-output safety |
| `src/fleet_rlm/rlm/delegation_metrics.py` | Content-free evidence for delegation behavior |
