# Observability
Active contributors: Zachary BENSALEM


Observability covers two things: sanitized failure diagnostics at transport boundaries, and fail-soft Databricks-backed MLflow tracing controlled by the selected TOML profile. It must never change a Turn outcome.

## Purpose

The backend exposes no provider credentials or internal stack traces to clients, so failures are normalized into bounded, public diagnostics. Engineering observability is separate: live Turns may open a `fleet_turn` MLflow root span whose inputs, outputs, and attributes are sanitized and bounded before export. Tracing is optional and fail-soft. When MLflow or the tracking backend is unavailable, the backend continues without traces.

## Directory layout

```
src/fleet_rlm/observability/
├── __init__.py
├── failure_diagnostics.py  # normalize_turn_failure, trace_failure_category
├── mlflow_runtime.py       # MLflowRuntime lifespan-owned start/close
├── tracing.py              # configure_tracing, sanitization, content bounds
└── turn_tracing.py         # turn_trace root span, phase spans, annotate_trace_io
```

## Key abstractions

| Type | File | Description |
| --- | --- | --- |
| Failure diagnostic | `src/fleet_rlm/observability/failure_diagnostics.py` | `FailureDiagnostic` with `cause_type`, provider status category, and a closed public message. |
| Runtime lifecycle | `src/fleet_rlm/observability/mlflow_runtime.py` | `MLflowRuntime` state machine owned by FastAPI lifespan. |
| Trace config | `src/fleet_rlm/observability/tracing.py` | `configure_tracing`, `_sanitize_mlflow_span`, content bounds, tracking-uri selection. |
| Turn spans | `src/fleet_rlm/observability/turn_tracing.py` | `turn_trace`, `turn_phase_span`, `TraceSpanHandle`, `annotate_trace_io`. |

## How it works

```mermaid
flowchart TD
    FAIL[provider / child-runtime exception] --> NORM[normalize_turn_failure]
    NORM --> DIAG[FailureDiagnostic cause_type + category + public message]
    SET[selected TOML profile] --> CONFIG[configure_tracing]
    CONFIG -->|active| TURN[turn_trace fleet_turn root span]
    CONFIG -->|inactive / soft-fail| NOOP[no-op handle trace_id=None]
    TURN --> SANITIZE[_sanitize_mlflow_span export boundary]
    TURN --> IO[annotate_trace_io + phase spans]
    LIFECYCLE[MLflowRuntime.start/close] --> CONFIG
    LIFECYCLE --> FLUSH[flush_tracing on close]
```

`configure_tracing` reads the resolved `Settings`, sets the tracking URI, samples by `trace_sampling_ratio`, validates a Unity Catalog trace-location mismatch, enables async logging, installs the `_sanitize_mlflow_span` span processor, and calls `mlflow.dspy.autolog(log_traces=True, log_traces_from_eval=False, silent=True)`. Sanitization redacts credential-like keys and operational content and bounds every readable field to `trace_content_max_chars`. `turn_trace` opens a `fleet_turn` CHAIN span per live Turn and yields a `TraceHandle`; a policy-controlled `traceId` may appear only as optional `messageMetadata` on existing `start`/`finish` SSE chunks, never as a new event kind or credential-bearing payload.

`failure_diagnostics.normalize_turn_failure` walks the exception cause chain and returns a closed message: adapter parse errors, classified Daytona provider errors (via `sanitize_provider_message`), or a bounded type name for unknown causes. `trace_failure_category` maps exceptions to bounded categories (`unauthorized`, `cleanup_failed`, `timeout`, `cancelled`) for internal trace metadata.

## Integration points

- The FastAPI lifespan in `src/fleet_rlm/app.py` starts `MLflowRuntime` before composition and closes it during shutdown.
- `turn_trace` is wired at the Turn boundary in the coordinator/runner path so live Turns open a root span when tracing is active.
- The `[mlflow]` TOML policy controls `tracing_enabled`, `expose_trace_id`, `async_logging`, `trace_sampling_ratio`, and `trace_content_max_chars`; see [Configuration](systems--configuration).
- Databricks auth stays on `DATABRICKS_HOST`/`DATABRICKS_TOKEN` or databricks-cli, outside FLEET secrets. `scripts/validate_mlflow_tracing.py` validates the tracing setup.

## Entry points for modification

- Add a failure classification by editing `src/fleet_rlm/observability/failure_diagnostics.py`.
- Change tracing configuration, content bounds, or sanitization in `src/fleet_rlm/observability/tracing.py`.
- Change how Turn spans open or annotate in `src/fleet_rlm/observability/turn_tracing.py`.
- Change lifespan startup/flush behavior in `src/fleet_rlm/observability/mlflow_runtime.py`.

## Key source files

| File | Role |
| --- | --- |
| `src/fleet_rlm/observability/failure_diagnostics.py` | Sanitized failure diagnostics. |
| `src/fleet_rlm/observability/mlflow_runtime.py` | Lifespan-owned MLflow startup and flush. |
| `src/fleet_rlm/observability/tracing.py` | MLflow configuration and sanitization. |
| `src/fleet_rlm/observability/turn_tracing.py` | `fleet_turn` root span and phase spans. |
| `scripts/validate_mlflow_tracing.py` | Tracing validation script. |

See [MLflow tracing](features--mlflow-tracing) for the feature-level behavior and [Configuration](systems--configuration) for the policy fields that drive it.
