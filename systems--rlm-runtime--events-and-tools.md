# Events and tools

Three modules define what the outside world can see: `src/fleet_rlm/rlm/events.py` declares the closed `RuntimeEvent` union, `src/fleet_rlm/rlm/tool_observer.py` wraps host tools with fail-closed projections, `src/fleet_rlm/rlm/tool_guards.py` adds per-Turn integrity and progress safeguards, and `src/fleet_rlm/rlm/recursive_calls.py` bounds sub-LM recursion. Together they are the only channels through which live Turn evidence leaves the runtime.

## Purpose

Fleet streams typed evidence instead of raw model or provider text. Every observation is a frozen dataclass in a closed union with monotone sequencing and exactly one terminal detail per run. Host tool calls are observed through allowlisted projections; a tool without a declared view exposes only identity, name, status, and a fixed failure message.

## Key abstractions

| Abstraction | File | Contract |
|---|---|---|
| `RuntimeEvent` | `src/fleet_rlm/rlm/events.py` | Immutable envelope: `schema_version` 1, ids, `sequence`, `timestamp`, typed `detail` |
| `RuntimeEventDetail` union | `src/fleet_rlm/rlm/events.py` | 23 kinds: run lifecycle, steps, `RLMReasoning`/`RLMCode`/`RLMOutput`, tool start/completed/failed, skill/attachment, `Usage`, `StructuredResult`, `TextDelta`/`TextCompleted`, terminal details, `WarningEvent` |
| `EventRecorder` | `src/fleet_rlm/rlm/events.py` | Assigns strictly increasing sequences; `EventSequenceError` on any detail after a terminal |
| `RunFailed` | `src/fleet_rlm/rlm/events.py` | Closed failure `code` union and `RunFailedMessage` literal; no free-form provider text |
| `ToolEventView` | `src/fleet_rlm/rlm/tool_observer.py` | Per-tool input/output projections; failures collapse to "Tool arguments are invalid" / "Tool failed" unless the exception carries `public_message` |
| `observe_tool` | `src/fleet_rlm/rlm/tool_observer.py` | Returns a fresh `dspy.Tool` preserving DSPy validation; emits `ToolStarted`/`ToolCompleted`/`ToolFailed`, enforces authorization probes, rejects async host tools |
| `TurnToolGuards` | `src/fleet_rlm/rlm/tool_guards.py` | Consolidates `TurnIntegrityLedger` and `ToolProgressGuard` per Turn |
| `RecursiveRLMExecutor` | `src/fleet_rlm/rlm/recursive_calls.py` | The `rlm_query` tool: bounded child RLMs with depth/call/prompt limits |

## How it works

```mermaid
flowchart TD
    TOOL[dspy.Tool] --> OBS[observe_tool wrapper]
    OBS --> VIEW{ToolEventView}
    VIEW -->|allowlisted| EV[ToolStarted / ToolCompleted]
    VIEW -->|failure| FAIL[ToolFailed, fixed message]
    OBS --> GUARD[TurnToolGuards]
    GUARD -->|repeated no-progress| WARN[WarningEvent tool_no_progress]
    GUARD -->|not allow_repeated_identical| NP[TurnNoProgressError]
    EV --> REC[EventRecorder]
    REC --> STREAM[RuntimeEvent stream]
    RQ[rlm_query] --> CHILD[RecursiveRLMExecutor]
    CHILD --> OBS2[observed child tool]
```

Guard details:

- `TurnIntegrityLedger` tracks required workspace targets extracted from the request text by `workspace_obligations`, keeps failed mutations unresolved, and only clears them when a later read verifies content by SHA-256 against the written body. Unresolved targets surface as `TurnIntegrityFailureError`.
- `ToolProgressGuard` fingerprints `(tool, arguments, result)` with SHA-256 and raises one bounded `WarningEvent` (`tool_no_progress`) for identical consecutive calls; unless the view sets `allow_repeated_identical`, the runner raises `TurnNoProgressError`.
- `RecursiveRLMExecutor._call` limits recursion with `RecursiveRLMOptions` (`max_depth` 2, `max_calls` 4, `max_prompt_chars` 50000, child iteration/call/output caps). At the depth cap it falls back to a plain `dspy.Predict` on the sub LM (`depth_fallback`). Each child runs a fresh interpreter from the injected factory, validates outputs through `prediction_result`, and records termination mode (`typed_submit`, `native_extraction_fallback`, or `child_error`). Aggregate evidence goes out as `RecursiveCallSummary` counts only, never content.

Sequencing invariants: `EventRecorder.record` raises after one terminal detail; replay uses the same union, and `RunStarted`/`RunCompleted` carry a `delivery` literal of `live` or `replay`. `Usage` and tool input/output payloads are deep-frozen into immutable JSON-compatible structures at construction.

## Integration points

- `api/sse.py` projects this union to the public stream; see [SSE stream](api--sse-stream).
- `src/fleet_rlm/rlm/runner.py` creates the recorder, binds observers, wraps each spec tool with its `ToolEventView` from `RLMExecutionSpec.tool_event_views`, and seeds guards from `workspace_obligations(request)`.
- Terminal errors map to the taxonomy in `src/fleet_rlm/rlm/errors.py` (`TurnCancelledError`, `TurnTimeoutError`, `TurnNoProgressError`, `TurnIntegrityFailureError`, `TurnParseExhaustedError`).
- The TUI renders these events as the operator timeline; see [Turn execution](features--turn-execution).

## Entry points for modification

- Adding an event kind means extending the union, `RUNTIME_DETAIL_TYPES`, the SSE projection, and generated client contracts together.
- New host tools default to opaque: declare an explicit `ToolEventView` to expose anything beyond identity.
- Recursion policy changes belong in `RecursiveRLMOptions`; per-Turn bounds are validated at construction, not at call time.

Related: [RLM runtime](systems--rlm-runtime), [DSPy contract](systems--rlm-runtime--dspy-contract), [Turn pipeline](systems--turn-pipeline).
