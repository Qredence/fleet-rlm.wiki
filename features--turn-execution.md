# Turn execution
Active contributors: Zachary BENSALEM, Zochory


## Purpose

A Turn is one user request processed by one claimed Run and one fresh native
DSPy `3.3.1` RLM invocation. The backend streams typed evidence over SSE,
commits only after successful settlement, and releases provider resources
through the same ownership path.

## How it works

The client sends `POST /api/sessions/{session_id}/turns` with an
`Idempotency-Key`. `src/fleet_rlm/api/routes/turns.py` validates the request
and projects the asynchronous `OpenedTurnStream`. `TurnRuntime` in
`src/fleet_rlm/chat/turn_runtime.py` then:

1. calls `RunLifecycle.begin()` to replay a committed request or claim a new
   Run;
2. starts the claim heartbeat and runs `DefaultRunPreparer` before stream
   headers;
3. sends the prepared `RLMExecutionContext` to the RLM runner;
4. drains Runtime Events while watching claim loss;
5. passes the `RLMOutcome` to `RunLifecycle.finish()` for Artifact promotion,
   result-snapshot handling, and atomic Turn commit or failure settlement;
6. emits the committed suffix and one terminal event, then closes the stream
   and prepared resources.

```mermaid
sequenceDiagram
    participant Client
    participant Route as turns.py
    participant Runtime as TurnRuntime
    participant Life as RunLifecycle
    participant Prep as DefaultRunPreparer
    participant RLM as RLM runner

    Client->>Route: POST turn + Idempotency-Key
    Route->>Runtime: open(OpenTurnCommand)
    Runtime->>Life: begin()
    alt replay
        Life-->>Runtime: CommittedRunReplay
        Runtime-->>Client: replay SSE + terminal
    else new claim
        Runtime->>Prep: prepare(claim, deadline)
        Prep-->>Runtime: PreparedTurn
        Runtime->>RLM: stream(RLMExecutionContext)
        RLM-->>Runtime: Runtime Events + RLMOutcome
        Runtime->>Life: finish(outcome)
        Life-->>Runtime: settlement receipt
        Runtime-->>Client: live suffix + terminal + DONE
    end
```

The RLM runner builds one fresh `dspy.RLM` with a caller-owned Daytona
interpreter. Root recursion and host tools stay within the policy budgets.
Reasoning, code, output, and tool observations are projected into the
transport-neutral event vocabulary before `src/fleet_rlm/api/sse.py` maps them
to AI SDK UI v1 chunks.

Preparation failures happen before headers where possible. After streaming
starts, errors become closed public events, never late HTTP status changes.
Claim loss revokes `RunAuthority`, blocks commit and host effects, and retains
late cleanup until provider tasks settle.

## Integration points

- [Turn pipeline](systems--turn-pipeline) documents ownership.
- [RLM runtime](systems--rlm-runtime) documents execution.
- [SSE stream](api--sse-stream) documents the public wire contract.
- [Idempotency and cancellation](features--idempotency-cancellation) documents
  retries and durable cancellation.
- [Daytona runtime](systems--daytona-runtime) owns the provider.

## Key source files

| File | Role |
| --- | --- |
| `src/fleet_rlm/api/routes/turns.py` | Turn route and public error projection |
| `src/fleet_rlm/chat/turn_runtime.py` | Claim, stream, settlement, and cleanup orchestration |
| `src/fleet_rlm/chat/preparation.py` | Prepared Turn construction |
| `src/fleet_rlm/chat/run_lifecycle.py` | Durable commit and failure settlement |
| `src/fleet_rlm/rlm/runtime.py` | Fresh native RLM execution |
| `src/fleet_rlm/api/sse.py` | Runtime Event to SSE projection |
