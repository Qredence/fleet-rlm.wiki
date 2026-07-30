# Turn execution

Submitting a Turn starts one streamed Run on a Session: the backend validates the request, claims the Turn atomically, executes one fresh native `dspy.RLM`, and streams typed evidence over SSE until exactly one terminal event. This page describes what the operator observes; pipeline internals live in [Turn pipeline](systems--turn-pipeline).

## Submission and validation

A Turn is submitted with `POST /api/sessions/{session_id}/turns` carrying an `Idempotency-Key` header, request text, attachment IDs, and Skill selections (`/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/api/routes/turns.py`). Before any streaming begins, the backend resolves the local workspace scope, validates attachments and zero-to-four exact Skill selections, and claims the Turn through `TurnLifecycle.begin()`. Failures here are ordinary HTTP errors (404, 409, 422, 503, 504); once the SSE `200` headers go out, all later failures appear as one sanitized terminal stream event.

## Streamed evidence kinds

During the Run, `RLMRunner` emits typed `RuntimeEvent` values (`/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/rlm/events.py`) and `api/sse.py` projects them to AI SDK UI v1 chunks. Operators see:

- Reasoning (`reasoning-start`/`reasoning-delta`) from DSPy callbacks.
- Code (`data-rlm-code`) and output (`data-rlm-output`) observed at the interpreter boundary.
- Tool calls (`tool-input-available`, `tool-output-available`, `tool-output-error`) with bounded metadata only.
- Status, Skill activation (`data-skill`), attachment reads, warnings, Artifact notices, usage (`data-usage`), and the final answer text (`text-delta`).

Reasoning, code, and output are preserved up to configured bounds; tool views expose only allowlisted fields, and provider failures use closed public messages.

## Terminal outcomes

Every Run ends with exactly one terminal event: `run.completed` on success, or `run.failed`, `run.cancelled`, or `run.timed_out` with a public failure message. A successful finish validates the typed result, promotes any Artifact Candidates, and commits atomically. A failed commit advances no Session history and publishes no Artifact.

## Timeline rendering

In the terminal, evidence renders as a monochrome operator timeline in native scrollback (`/Volumes/SSD-T7/qredence-environnement/fleet-rlm/tools/fleet-tui/src/tui/projection.ts`). On reload, the durable `CommittedTurn` is the only replay source; the completed native trajectory reconciles any gaps between live observation and committed evidence (`/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/rlm/runner.py`).

## Related pages

- [Idempotency and cancellation](features--idempotency-cancellation)
- [Turn pipeline internals](systems--turn-pipeline)
- [SSE stream contract](api--sse-stream)
- [Turn sequence diagram](overview--architecture)
