# MLflow tracing
Active contributors: Zachary BENSALEM, Zochory


## Purpose

Fleet emits optional MLflow traces as engineering observability. A live Turn
gets a `fleet_turn` root span with bounded request/response annotations,
preparation and execution phase spans, and selected DSPy/LM child telemetry.
Tracing is fail-soft: an unavailable destination or exporter never changes
Turn settlement.

Implementation ownership is in
[Observability](systems--observability).

## How it works

`src/fleet_rlm/observability/mlflow.py` owns the lifespan-scoped
`MLflowRuntime` state. `src/fleet_rlm/observability/tracing.py` owns
configuration, sampling, span creation, sanitization, and trace handles.
`src/fleet_rlm/observability/diagnostics.py` owns safe failure categories.

The committed policy enables local tracing at
`http://127.0.0.1:5001`, experiment `fleet-rlm`, asynchronous logging, full
sampling, and optional trace-id exposure. `fleet cli` supervises the local
MLflow process when policy requests it. A custom policy may select another
destination; no managed profile is committed in the current TOML.

`TurnRuntime` opens preparation and execution `turn_trace` spans. RLM
callbacks open bounded LM and reasoning spans. Span values are sanitized,
depth-limited, and character-bounded. Credential-shaped keys, private paths,
provider bodies, prompts, and raw exception text are not exported.

When `mlflow.expose_trace_id` is enabled, the root trace id is projected only
onto existing `start` and `finish` SSE metadata. It is not a new Runtime Event
kind and does not replace the canonical Runtime Event stream.

```mermaid
graph LR
    App["FastAPI lifespan"] --> Runtime["MLflowRuntime"]
    Runtime --> Configure["configure_tracing"]
    Configure --> Root["fleet_turn root span"]
    Root --> Phase["Turn preparation/execution spans"]
    Phase --> DSPy["bounded DSPy callback spans"]
    Root --> SSE["optional traceId in SSE metadata"]
    Configure -->|unavailable| Noop["no-op tracing"]
```

## Failure behavior

Startup attempts happen outside the request path. Unavailable MLflow,
configuration failure in the optional tracing path, export failure, and
shutdown failure become inactive or unavailable runtime state. `turn_trace()`
and `turn_phase_span()` become no-ops when no active root exists. The Turn
heartbeat and durable outcome do not depend on exporter success.

## Validation

`scripts/validate_mlflow_tracing.py` is the explicit operator probe. It loads
the selected policy, emits one trace, and validates the configured destination.
Ordinary unit and integration checks use tracing doubles or the fail-soft path;
they do not infer live tracing credentials.

## Integration points

- Policy: [Profiles and policy](features--profiles-and-policy).
- Turn orchestration: [Turn pipeline](systems--turn-pipeline).
- RLM callbacks: [DSPy contract](systems--rlm-runtime--dspy-contract).
- Public stream: [Runtime events](primitives--runtime-events).

## Key source files

| File | Role |
| --- | --- |
| `src/fleet_rlm/observability/mlflow.py` | MLflow lifespan state machine |
| `src/fleet_rlm/observability/tracing.py` | Configuration, spans, sampling, and sanitization |
| `src/fleet_rlm/observability/diagnostics.py` | Safe diagnostic categories |
| `src/fleet_rlm/rlm/_dspy_compat.py` | RLM reasoning and trace callbacks |
| `src/fleet_rlm/chat/turn_runtime.py` | Preparation/execution trace ownership |
| `scripts/validate_mlflow_tracing.py` | Explicit trace validation probe |
