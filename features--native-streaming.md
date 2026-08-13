# Native streaming
Active contributors: Zachary BENSALEM


Native streaming is the path that turns live RLM reasoning into text an operator can watch. Every detail the RLM produces during a Turn becomes a transport-neutral `RuntimeEvent`, which `api/sse.py` projects into typed AI SDK UI frames delivered over SSE, which the pi-tui client renders. Live per-iteration reasoning is streamed on this path; `dspy.RLM(verbose=...)` is host-logger-only and never appears in the operator view.

## Purpose

An RLM Turn can take a long time. The operator needs to see, as it happens, the model's reasoning, the Python it writes, the interpreter output, and the host tools it calls. Native streaming exists so this evidence reaches the client in near real time, in a strict order, and is then reconciled against the final trajectory so the durable record matches what the operator saw.

## How it works

```mermaid
flowchart LR
    RLM[dspy.RLM + Daytona interpreter] -->|bind_observer| OBS[interpreter / tool observer]
    OBS --> EV[RuntimeEvent envelope in src/fleet_rlm/rlm/events.py]
    EV --> PROJ[AISDKUIProjector in api/sse.py]
    PROJ --> CHUNK[typed Fleet UI chunk in api/ui_stream.py]
    CHUNK --> SSE[SSE stream: one start, one terminal, DONE last]
    SSE --> TUI[pi-tui fleet-turn-stream.ts / sse.ts]
    FINAL[completed DSPy trajectory] --> REC[reconcile_trajectory in trajectory_projection.py]
    REC --> EV
```

A fresh native `dspy.RLM` runs inside a Daytona Sandbox with a caller-owned interpreter. The interpreter's `bind_observer` and the wrapped host tools emit observation details. Each observation becomes an immutable `RuntimeEvent` envelope carrying `schema_version`, `event_id`, `run_id`, `session_id`, a strictly increasing `sequence`, a timestamp, and one closed typed `detail`.

The typed details are the closed vocabulary in `src/fleet_rlm/rlm/events.py`: `RunStarted`, `Status`, `StepStarted`/`StepFinished`, `RLMReasoning`, `RLMCode`, `RLMOutput`, `ToolStarted`/`ToolCompleted`/`ToolFailed`, `SkillActivated`/`SkillLoaded`, `AttachmentRead`, `WarningEvent`, `ArtifactCreated`, `Usage`, `StructuredResult`, `TextDelta`/`TextCompleted`, and the terminal `RunCompleted`/`RunFailed`/`RunCancelled`/`RunTimedOut`. `EventRecorder` assigns the sequence and refuses to emit a second terminal detail, so each stream has exactly one terminal event.

`AISDKUIProjector` in `src/fleet_rlm/api/sse.py` turns each event into one or more typed chunks in the AI SDK UI v1 shape: `start`, `start-step`/`finish-step`, `reasoning-start`/`reasoning-delta`/`reasoning-end`, `data-rlm-code`, `data-rlm-output`, `tool-input-available`/`tool-output-available`/`tool-output-error`, `data-status`, `data-skill`, `data-attachment`, `data-artifact`, `data-usage`, `data-structured-result`, `text-start`/`text-delta`/`text-end`, `finish`, `abort`, and `error`. Every chunk is validated against the discriminated `FleetUIMessageChunk` union in `src/fleet_rlm/api/ui_stream.py` before it is serialized, and `src/fleet_rlm/api/openapi.py` derives the chunk schemas for the OpenAPI contract.

## Observation at the interpreter boundary

Live code and output are observed at the interpreter boundary and through host tools, not by reading DSPy internals. `RLMReasoning` and `RLMCode` are emitted as the interpreter streams them. `RLMOutput` deltas carry one per-step stream identity, and the final non-delta correction for a step is projected as a stable `is_final` row that upserts the same stream instead of appending a second card.

## Reconciliation

When the Turn completes, `src/fleet_rlm/rlm/trajectory_projection.py` reconciles the completed DSPy trajectory against the live observations. A live row whose public payload already matches (type, step, stream id, projected text) is kept and its flags are corrected to canonical values without re-emitting content. A genuinely differing same-step detail is replaced and re-emitted under the same stable step id, so the TUI upserts rather than duplicates. A live reasoning stream that must be corrected is closed first, then reopened under a distinct `:canonical`-suffixed stream id so strict clients never see a reopened AI SDK part. Reconciliation retains one canonical output part per step.

The SSE stream itself is framed as one `start`, one terminal chunk, and a final `[DONE]` sentinel. The TUI consumes this through `tools/fleet-tui/src/fleet-turn-stream.ts` for strict lifecycle and `tools/fleet-tui/src/sse.ts` for frame and chunk validation. The generated chunk validation tables in `tools/fleet-tui/src/generated/fleet-ui-chunk-validation.ts` are produced by `scripts/generate_tui_chunk_validation.py` and kept in sync via `make api-sync`.

## Integration points

- Runtime events are transport-neutral and backend-owned; only `api/sse.py` projects the public AI SDK UI v1 stream.
- `src/fleet_rlm/api/ui_message.py` projects durable assistant results on reload, keeping the live transport union separate from the durable `AssistantPart` vocabulary.
- The TUI's live projection and durable reload projection share helpers in `tools/fleet-tui/src/tui/projection-helpers.ts`.

## Entry points for modification

- Add a new observation type by extending the detail union in `src/fleet_rlm/rlm/events.py` and its projection in `api/sse.py`.
- Change the typed chunk transport in `src/fleet_rlm/api/ui_stream.py`, then run `make api-sync` to regenerate OpenAPI and TUI types.
- Adjust reconciliation behavior in `src/fleet_rlm/rlm/trajectory_projection.py`.

## Key source files

| File | Role |
| --- | --- |
| `src/fleet_rlm/rlm/events.py` | Closed `RuntimeEvent` envelope and detail vocabulary. |
| `src/fleet_rlm/api/sse.py` | `AISDKUIProjector`, RuntimeEvent to chunk projection. |
| `src/fleet_rlm/api/ui_stream.py` | Typed `FleetUIMessageChunk` discriminated union. |
| `src/fleet_rlm/rlm/trajectory_projection.py` | Live/trajectory reconciliation and canonical stream ids. |
| `src/fleet_rlm/api/ui_message.py` | Durable assistant result reload projection. |
| `scripts/generate_tui_chunk_validation.py` | Generated TUI chunk validation tables. |
| `tools/fleet-tui/src/fleet-turn-stream.ts` | TUI stream lifecycle. |
| `tools/fleet-tui/src/sse.ts` | TUI SSE frame and chunk validation. |

Native streaming is the operator-facing execution surface. The optional trace metadata that appears on the `start`/`finish` chunks is covered in [MLflow tracing](features--mlflow-tracing), and the full lifecycle around a Turn is in [Turn execution](features--turn-execution).
