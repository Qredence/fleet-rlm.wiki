# Runtime events
Active contributors: Zachary BENSALEM


Runtime Events are transport-neutral delivery records emitted during a Turn: reasoning, code, output, tool activity, Skill activation, lifecycle, and terminal outcomes. They carry an immutable envelope and are projected by `src/fleet_rlm/api/sse.py` into the public AI SDK UI v1 stream. They are separate from durable assistant content, which uses the `AssistantPart` vocabulary covered on [Sessions and Turns](primitives--sessions-and-turns).

## Purpose

Events give the operator live visibility into a running Turn without coupling the runtime to a transport. The RLM runtime emits closed typed details; only the SSE layer projects them onto the wire. The TUI validates received frames against generated chunk tables. Terminal events are guarded so exactly one terminal is emitted per Run.

## Object model

`src/fleet_rlm/rlm/events.py` defines the delivery records:

- **RuntimeEvent**: the immutable envelope: `schema_version` 1, `event_id`, `run_id`, `session_id`, an increasing `sequence`, `timestamp`, and one `detail`. `kind` is derived from the detail.
- **RuntimeEventDetail**: the closed union: `RunStarted`, `Status`, `StepStarted`, `StepFinished`, `RLMReasoning`, `RLMCode`, `RLMOutput`, `ToolStarted`, `ToolCompleted`, `ToolFailed`, `SkillActivated`, `SkillLoaded`, `AttachmentRead`, `WarningEvent`, `ArtifactCreated`, `Usage`, `StructuredResult`, `TextDelta`, `TextCompleted`, `RunCompleted`, `RunFailed`, `RunCancelled`, `RunTimedOut`.
- **Terminal details**: `RunCompleted`, `RunFailed`, `RunCancelled`, `RunTimedOut`.
- **EventRecorder**: assigns strictly increasing delivery metadata and guards one terminal; a duplicate or post-terminal detail raises `EventSequenceError`.
- **ObservationDetail**: the subset of details (`StepStarted` through `ToolFailed`) observed at the interpreter and host-tool boundary.

Events are JSON-compatible by construction: `ToolStarted`/`ToolCompleted`/`Usage`/`StructuredResult` freeze their payloads, and `RunFailedMessage` is a closed public `Literal`. On the wire, `src/fleet_rlm/api/ui_stream.py` owns the typed live chunk union shared by SSE and OpenAPI, and `src/fleet_rlm/api/sse.py` (`AISDKUIProjector`) projects each `RuntimeEvent` into AI SDK UI v1 chunks.

## Where it appears

| System | Appearance |
| --- | --- |
| Runtime | Events emitted by the RLM runner and host tools in `src/fleet_rlm/rlm/events.py`. |
| SSE projection | `AISDKUIProjector` in `src/fleet_rlm/api/sse.py`. |
| Transport union | Typed live chunk union in `src/fleet_rlm/api/ui_stream.py`. |
| Turn route | The SSE generator in `src/fleet_rlm/api/routes/turns.py` projects events as chunks. |
| TUI | `tools/fleet-tui/src/fleet-turn-stream.ts`, `tools/fleet-tui/src/sse.ts`, and `tools/fleet-tui/src/tui/live-projection.ts`. |
| OpenAPI | Derives the root contract from the same chunk models. |

## How events flow

```mermaid
sequenceDiagram
    participant R as RLMRunner
    participant H as Host tools
    participant E as EventRecorder
    participant P as AISDKUIProjector
    participant C as Client

    R->>E: RLMReasoning / RLMCode / RLMOutput
    H->>E: ToolStarted / ToolCompleted / ToolFailed
    R->>E: RunStarted, Status, StepStarted/Finished
    E->>P: RuntimeEvent envelope (sequence, one terminal)
    P->>C: AI SDK UI v1 chunks over SSE
    E-->>P: exactly one terminal (completed/failed/cancelled/timed_out)
```

Invariants: `sequence` strictly increases per Run; at most one terminal event is emitted; reasoning and code use `is_delta`/`is_final` and optional `stream_id` for streaming deltas; and live transport chunks never reuse durable `AssistantPart` models. When policy enables MLflow tracing, an optional `traceId` may appear on existing `start`/`finish` chunk `messageMetadata`, never as a new event kind.

## Key source files

| File | Role |
| --- | --- |
| `src/fleet_rlm/rlm/events.py` | Closed Runtime Event delivery records and `EventRecorder`. |
| `src/fleet_rlm/api/sse.py` | Public AI SDK UI v1 SSE projection. |
| `src/fleet_rlm/api/ui_stream.py` | Typed live transport chunk union. |
| `src/fleet_rlm/api/routes/turns.py` | SSE generator that streams projected events. |
| `tools/fleet-tui/src/sse.ts` | TUI frame/chunk validation. |

See also [Turn pipeline](systems--turn-pipeline) for implementation depth.
