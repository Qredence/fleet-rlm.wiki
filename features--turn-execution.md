# Turn execution

Active contributors: Zachary BENSALEM, Zochory

## Purpose

A Turn is Fleet RLM's unit of conversation work: one user message answered by
one fresh recursive language model run inside an isolated Daytona sandbox.
This page describes what happens from the moment a client POSTs a turn until
the stream closes. Implementation detail for each stage lives in
[systems/turn-pipeline](../systems/turn-pipeline/); the transport contract
lives in [api/sse-stream](api--sse-stream).

## How it works

A client requests a Turn with `POST /api/sessions/{session_id}/turns` and a
required `Idempotency-Key` header
(`src/fleet_rlm/api/routes/turns.py`). The route returns an SSE response
immediately and opens the Run inside the stream generator, so claim and
preparation failures project as closed `error` + `finish` chunks instead of
changed HTTP statuses. The stages are:

1. **Validation.** FastAPI validates `CreateTurnRequest` (text, attachment
   ids, skill selections) and the route builds an `OpenTurnCommand` with the
   deterministic local user/workspace scope
   (`src/fleet_rlm/api/dependencies.py`).
2. **Claim.** `TurnCoordinator.open_owned` hands the command to
   `RunLifecycle.begin()`, which either replays a matching prior request or
   atomically claims a new Run; a second concurrent Turn on the same session
   fails with "A Turn is already running". See
   [Idempotency and cancellation](features--idempotency-cancellation).
3. **Preparation.** `DefaultRunPreparer`
   (`src/fleet_rlm/chat/run_preparation.py`) assembles bounded context,
   tools, skills, staged attachments, and the Daytona sandbox environment.
   While preparation runs, the route emits repeating transient
   `data-status` (phase=preparation) prelude chunks as heartbeats.
4. **Execution.** `RLMRunner` (`src/fleet_rlm/rlm/runner.py`) builds one
   fresh native DSPy 3.3.x `dspy.RLM` per Turn through
   `src/fleet_rlm/rlm/dspy_contract.py` and drives it against a
   caller-owned Daytona interpreter. Root turns may use native
   `llm_query`/`llm_query_batched` and bounded child RLMs
   ([Recursive turns](features--recursive-turns)).
5. **Streaming.** Reasoning, tool calls, interpreter code and output, text,
   and status arrive as transport-neutral RuntimeEvents and are projected
   onto the AI SDK UI v1 stream solely by `src/fleet_rlm/api/sse.py`.
6. **Commit.** `RunLifecycle.finish()` writes the result snapshot, promotes
   [Artifact candidates](features--artifacts-publication), and performs the atomic
   Turn Commit. `TurnCoordinator` then settles the stream with exactly one
   `run.completed` terminal, orders cleanup, and releases the sandbox lease.

```mermaid
sequenceDiagram
    participant C as Client
    participant API as API route (turns.py)
    participant TC as TurnCoordinator
    participant RP as RunPreparer
    participant RR as RLMRunner / Daytona interpreter
    participant RL as RunLifecycle
    C->>API: POST turn + Idempotency-Key
    API-->>C: SSE open, transient preparation prelude
    API->>TC: open_owned(OpenTurnCommand)
    TC->>RL: begin() replay or atomic claim
    TC->>RP: prepare(context, tools, environment)
    RP-->>TC: prepared Run environment
    TC->>RR: execute fresh dspy.RLM
    loop reasoning / tools / code / output
        RR-->>API: RuntimeEvents
        API-->>C: AI SDK UI v1 chunks
    end
    RR-->>RL: finish() snapshot, artifact promotion, commit
    RL-->>TC: committed result
    TC-->>C: run.completed terminal + [DONE]
```

## Error and timeout behavior

Open failures map to closed public messages ("Session not found",
"Turn preparation timed out", "Turn is unavailable", and so on) via
`_open_failure_message` in `src/fleet_rlm/api/routes/turns.py`; raw
exceptions, stack traces, and provider details never reach the client.
A preparation cancellation projects one `abort` chunk. Client disconnects
are not turn failures: the ownership handle in
`src/fleet_rlm/chat/run_runtime_owner.py` adopts the pending open and
settles it, so a claim is never stranded.

## Integration points

- [systems/turn-pipeline](../systems/turn-pipeline/) owns coordinator,
  lifecycle, preparation, and ownership internals.
- [systems/daytona-runtime](../systems/daytona-runtime/) supplies the
  sandbox, interpreter, and tool broker.
- [systems/rlm-runtime](../systems/rlm-runtime/) owns the DSPy contract and
  recursion.
- [Attachments](features--attachments) stage into the sandbox during preparation.
- [systems/observability](systems--observability) attaches fail-soft
  MLflow tracing and PostHog events without changing turn outcomes.

## Key source files

| Path | Role |
| --- | --- |
| `src/fleet_rlm/api/routes/turns.py` | SSE route, prelude heartbeats, closed error projection |
| `src/fleet_rlm/chat/turn_coordinator.py` | Stream orchestration, terminal ordering, cleanup |
| `src/fleet_rlm/chat/run_lifecycle.py` | Begin/finish, commit, artifact promotion, settlement |
| `src/fleet_rlm/chat/run_preparation.py` | Context, tools, environment assembly |
| `src/fleet_rlm/rlm/runner.py` | Fresh `dspy.RLM` execution per Turn |
| `src/fleet_rlm/api/sse.py` | Sole owner of the public SSE projection |
