# Turn execution
Active contributors: Zachary BENSALEM


A Turn is one user request executed by a fresh native `dspy.RLM`. This page describes what happens between the moment the operator submits a Turn and the moment the final answer is committed to Session history. It is the primary feature page; [idempotency and cancellation](features--idempotency-cancellation) covers claims and retries in more depth.

## Purpose

The Turn is the unit of work in Fleet. The operator writes a prompt in the terminal client, presses send, and watches the RLM reason, run Python in a Daytona sandbox, call host tools (files, memory, skills), and submit a final answer. The backend guarantees that this whole process is idempotent, cancellable, and committed atomically: a successful Turn either advances Session history or it does not, never in between.

## How it works

The flow starts with `POST /api/sessions/{session_id}/turns`. It requires an `Idempotency-Key` header (1 to 128 characters) and validates the request before any stream bytes are sent.

1. **Validate the request.** The body is parsed into a `CreateTurnRequest`. Malformed or schema-invalid bodies fail as a normal HTTP error (for example 422) before headers are written. The backend checks the deterministic local scope, the referenced Attachments, and that any exact Skill selections resolve against the immutable bundled catalog.
2. **Open claim and prepare.** `TurnCoordinator.open()` runs claim acquisition (see [idempotency and cancellation](features--idempotency-cancellation)) and preparation inside the SSE generator. `DefaultRunPreparer.prepare()` acquires the Daytona environment, stages Attachments, builds the execution context, and constructs the host Tools. While this is happening the stream emits a transient `data-status` preparation prelude so the operator sees activity immediately.
3. **Stream RuntimeEvents.** `RLMRunner` runs one fresh native `dspy.RLM` and streams typed RuntimeEvents: reasoning, code, output, Tool activity, Skill loads. `api/sse.py` projects these onto the AI SDK UI v1 SSE stream that the pi-tui client renders.
4. **Commit atomically.** `RunLifecycle.finish()` validates the typed result, promotes Artifact Candidates (see [artifacts publication](features--artifacts-publication)), and writes the durable `CommittedTurn` in one transaction. A failed commit advances no history and publishes no Artifact identity.
5. **Emit exactly one terminal.** The stream ends with exactly one `run.completed` terminal (or a failure terminal) followed by `[DONE]`.

```mermaid
sequenceDiagram
    participant Op as Operator (pi-tui)
    participant R as POST /turns route
    participant C as TurnCoordinator
    participant P as DefaultRunPreparer
    participant Run as RLMRunner
    participant L as RunLifecycle
    Op->>R: POST + Idempotency-Key + body
    R->>R: validate scope, attachments, skills
    R->>C: open(command)
    C->>L: begin(claim)
    L-->>C: ClaimedRun
    C->>P: prepare(run)
    P-->>C: PreparedRun
    C->>Run: stream(prepared execution)
    Run-->>C: RuntimeEvents (reasoning/code/output/tools)
    C-->>R: SSE chunks (projected)
    R-->>Op: stream
    C->>L: finish(resolution)
    L->>L: promote artifacts + atomic commit
    L-->>C: CommittedTurnReceipt
    C-->>R: run.completed terminal
    R-->>Op: [DONE]
```

### What the operator sees

- A preparation heartbeat while the claim and environment are acquired.
- Live per-iteration reasoning, generated code, and output through the existing SSE/`RLMReasoning` path. `dspy.RLM(verbose=...)` is host-logger-only and is not operator-visible streaming.
- Tool and code/output cards rendered in the terminal timeline, foldable with Ctrl+O.
- Exactly one terminal event at the end: `run.completed`, or a failure terminal for a failed, cancelled, or timed-out Turn.

## Failure semantics

Failures that happen after the stream opens do not change the HTTP status. They are projected as closed chunks inside the stream:

- Claim or preparation failures emit an `error` chunk plus a `finish` chunk (`finishReason: error`) and then `[DONE]`.
- Cancellation emits one `abort` chunk and then `[DONE]`.
- A client disconnect never cancels the underlying open/claim: the route waits for `open` to settle so a durable claim is never stranded (see `_settle_open_after_disconnect` in `src/fleet_rlm/api/routes/turns.py`).

Public failure messages are closed and sanitized; raw `str(exc)`, stack traces, credentials, and Daytona/provider internals never reach the API client.

## Integration points

- `src/fleet_rlm/api/routes/turns.py` owns the SSE route and open-failure mapping.
- `src/fleet_rlm/chat/turn_coordinator.py` owns stream orchestration, terminal ordering, heartbeat coordination, and final cleanup.
- `src/fleet_rlm/chat/run_lifecycle.py` owns atomic commit and failure settlement.
- `src/fleet_rlm/chat/run_execution.py` owns the post-preparation execution state machine.
- `src/fleet_rlm/rlm/runner.py` executes the RLM and emits observations.
- `src/fleet_rlm/api/sse.py` projects RuntimeEvents onto the public stream.

## Entry points for modification

- To change open-failure messages, edit `_open_failure_message` in `src/fleet_rlm/api/routes/turns.py`.
- To change the preparation boundary or staged resources, edit `DefaultRunPreparer` in `src/fleet_rlm/chat/run_preparation.py`.
- To change the live SSE projection, edit `src/fleet_rlm/api/sse.py` (the only place that projects RuntimeEvents to the public stream).

## Key source files

| File | Role |
| --- | --- |
| `src/fleet_rlm/api/routes/turns.py` | SSE Turn route, claim/preparation open, open-failure projection |
| `src/fleet_rlm/chat/turn_coordinator.py` | Open, prepare, execute, settle, project, close |
| `src/fleet_rlm/chat/run_lifecycle.py` | Atomic commit and failure settlement |
| `src/fleet_rlm/chat/run_execution.py` | Post-preparation execution state machine |
| `src/fleet_rlm/chat/run_preparation.py` | Exact prepare-before-stream boundary |
| `src/fleet_rlm/rlm/runner.py` | Fresh native `dspy.RLM` and typed observations |
| `src/fleet_rlm/api/sse.py` | Public AI SDK UI v1 stream projection |
