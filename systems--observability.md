# Observability
Active contributors: Zachary BENSALEM, Zochory


## Purpose

`src/fleet_rlm/observability/` owns engineering traces, sanitized failure
diagnostics, and policy-controlled PostHog analytics. MLflow tracing and
analytics are fail-soft. They must never change a Turn result or expose
credentials, private paths, or raw provider exception bodies.

## Directory layout

```text
src/fleet_rlm/observability/
├── diagnostics.py       # public failure diagnostics and trace categories
├── dspy_callbacks.py     # callback shadow/contract records
├── mlflow.py             # lifespan-owned MLflow runtime state machine
├── posthog.py            # policy-controlled analytics client
└── tracing.py            # configuration, sanitization, and Turn spans

scripts/validate_mlflow_tracing.py  # explicit trace validation probe
```

## Key abstractions

| Type / function | File | Description |
| --- | --- | --- |
| `MLflowRuntime` | `src/fleet_rlm/observability/mlflow.py` | Owns one application's tracing startup and shutdown state. |
| `MLflowRuntimeState` | `src/fleet_rlm/observability/mlflow.py` | Explicit inactive, starting, active, unavailable, and closed states. |
| `configure_tracing()` | `src/fleet_rlm/observability/tracing.py` | Applies policy, destination, sampling, autologging, and sanitization. |
| `turn_trace()` | `src/fleet_rlm/observability/tracing.py` | Opens a fail-soft `fleet_turn` root span. |
| `turn_phase_span()` | `src/fleet_rlm/observability/tracing.py` | Records bounded nested work under an active Turn trace. |
| `FailureDiagnostic` | `src/fleet_rlm/observability/diagnostics.py` | Closed, sanitized failure projection for public boundaries. |
| `init_posthog()` | `src/fleet_rlm/observability/posthog.py` | Starts analytics only when policy and a named token allow it. |

## How it works

The FastAPI lifespan constructs `MLflowRuntime`, initializes PostHog, and
attempts tracing setup away from the request path. `configure_tracing()` uses
the selected policy, pins the sampling ratio, and installs a span processor
that bounds values and redacts credential-shaped keys. If the local tracking
server or another destination is unavailable, the runtime records an
unavailable state and Turns continue without traces.

The committed profile targets the local MLflow server at
`http://127.0.0.1:5001`, which the supervised `fleet cli` launcher starts or
reuses when tracing is enabled. A custom policy can target another MLflow
destination by declaring the relevant policy fields; no managed profile is
shipped in the current TOML.

Each live Turn gets a preparation and execution `fleet_turn` root span through
`turn_trace()` in `src/fleet_rlm/observability/tracing.py`. Nested phase and
DSPy callback spans carry bounded operational data. When policy enables trace
exposure, the root trace id appears only as optional `messageMetadata.traceId`
on existing `start` and `finish` SSE chunks. Runtime Events are not copied
into one span per event.

PostHog is initialized from `[defaults.posthog]`. Its project token is read
through the named `POSTHOG_PROJECT_TOKEN` reference when present. A stable
per-installation id is stored under the configured data root. Missing tokens,
disabled policy, initialization errors, and shutdown errors are no-ops.

```mermaid
graph TD
    App["FastAPI lifespan"] --> Runtime["MLflowRuntime"]
    Runtime --> Config["configure_tracing"]
    Config -->|unavailable| Noop["Turns continue without traces"]
    Config --> Root["fleet_turn root span"]
    Root --> Phase["Turn phase and DSPy spans"]
    Phase --> Sanitize["bounded span export"]
    Sanitize --> Store["local or configured MLflow destination"]
    Turn["TurnRuntime"] --> Root
    App --> PostHog["policy-controlled PostHog client"]
```

## Integration points

- `src/fleet_rlm/app.py` owns lifespan startup and shutdown.
- `src/fleet_rlm/chat/turn_runtime.py` wraps preparation and execution with
  `turn_trace()`.
- `src/fleet_rlm/rlm/program.py` and
  `src/fleet_rlm/rlm/_dspy_compat.py` provide DSPy callback surfaces.
- `src/fleet_rlm/api/sse.py` projects the optional trace id without adding a
  Runtime Event kind.
- [Operational monitoring](how-to-monitor) is the operator runbook;
  [MLflow tracing](features--mlflow-tracing) covers the feature contract.

## Entry points for modification

- Change destination, sampling, or sanitization in
  `src/fleet_rlm/observability/tracing.py`.
- Change lifespan state handling in
  `src/fleet_rlm/observability/mlflow.py`.
- Change analytics identity or event capture in
  `src/fleet_rlm/observability/posthog.py`.
- Add a public failure category only through
  `src/fleet_rlm/observability/diagnostics.py` and its API contract tests.

## Key source files

| File | Role |
| --- | --- |
| `src/fleet_rlm/observability/mlflow.py` | Lifespan tracing lifecycle |
| `src/fleet_rlm/observability/tracing.py` | Configuration, spans, sanitization, and trace-id access |
| `src/fleet_rlm/observability/diagnostics.py` | Sanitized failure classification |
| `src/fleet_rlm/observability/posthog.py` | Analytics client and installation identity |
| `src/fleet_rlm/observability/dspy_callbacks.py` | DSPy callback comparison records |
| `scripts/validate_mlflow_tracing.py` | Manual trace probe |
