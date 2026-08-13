# MLflow tracing
Active contributors: Zachary BENSALEM


MLflow tracing is fail-soft engineering observability for the Fleet backend. The selected TOML profile decides whether tracing runs, where traces land, and whether a `traceId` is exposed to the client. Tracing never changes Turn outcomes.

## Purpose

Fleet operators need to inspect what a Turn did after the fact without that inspection getting in the way of the run. MLflow tracing records a `fleet_turn` root span plus nested phase and DSPy spans for live Turns. It is deliberately separate from the product evidence stream (Runtime Events to SSE to TUI). Every setup step is fail-soft: if MLflow or the tracking backend is unavailable, the backend continues without traces.

## How it works

Tracing is configured once per application lifespan. `MLflowRuntime.start()` in the FastAPI lifespan calls `configure_tracing()`, which sets the tracking URI, the experiment, MLflow's DSPy inference callback, and a sanitizing span processor. `MLflowRuntime.close()` flushes async trace uploads on shutdown.

```mermaid
flowchart TD
    LIFESPAN[FastAPI lifespan] --> MLR[MLflowRuntime.start]
    MLR --> CONF[configure_tracing]
    CONF --> GATE{mlflow.tracing_enabled?}
    GATE -->|no| OFF[inactive]
    GATE -->|yes| DEST{destination}
    DEST -->|daytona / daytona-recursive| LOCAL[tracking_uri http://127.0.0.1:5001<br/>local MLflow server]
    DEST -->|daytona-managed| DBRX[tracking_uri databricks<br/>Unity Catalog trace location]
    DEST -->|bench profiles| DISABLED[tracing_enabled = false]
    CONF --> SETUP[set_tracking_uri + set_experiment<br/>+ mlflow.dspy.autolog + span processor]
    SETUP --> ACTIVE{active?}
    ACTIVE -->|yes| TURN[per-Turn fleet_turn root span]
    TURN --> EXPOSE{expose_trace_id?}
    EXPOSE -->|yes| SSE[optional traceId in messageMetadata on start/finish]
```

- **Destination follows the profile.** Interactive profiles (`daytona`, `daytona-recursive`) point at a supervised local server (`http://127.0.0.1:5001`, experiment `fleet-rlm`). The managed profile uses `tracking_uri = databricks` with Unity Catalog catalog/schema/table-prefix and a SQL warehouse id. Benchmark profiles set `tracing_enabled = false` and stay traceless.
- **Sampling and content are explicit policy.** `trace_sampling_ratio` is written to `MLFLOW_TRACE_SAMPLING_RATIO` so an ambient variable cannot change trace volume. `trace_content_max_chars` (default 10000) bounds readable trace content.
- **Per-Turn span.** `turn_trace()` opens a root `fleet_turn` CHAIN span with the session and run id, sets current-trace state to OK or ERROR, and annotates sanitized request and response. Nested `turn_phase_span` spans record bounded phase metadata. Runtime Events are not echoed as spans; observability comes from the root span, phase spans, and standard DSPy autolog spans.
- **traceId exposure is narrow.** A public `traceId` appears only as optional `messageMetadata` on existing `start`/`finish` SSE chunks, gated by `mlflow.expose_trace_id`. It is never a new RuntimeEvent kind and never carries credentials.
- **Sanitization at the boundary.** A span processor redacts credential-named keys, bounds text to the configured limit, and caps collection depth and width before export.

Fail-soft guarantees: missing required settings disable tracing, a dead HTTP tracking server is probed and skipped before it becomes the global target, and span open/annotation/flush failures are logged and suppressed. `turn_trace()` yields a no-op handle with `trace_id=None` when tracing is disabled or inactive, and outside an active trace `turn_phase_span` never imports MLflow at all.

## Integration points

- Lifespan startup and shutdown are owned by `MLflowRuntime` in `src/fleet_rlm/observability/mlflow_runtime.py`.
- Configuration, sanitization, and MLflow API details live in `src/fleet_rlm/observability/tracing.py`; the sanitizer reuses `src/fleet_rlm/rlm/sanitize.py`.
- Per-Turn spans are opened through `src/fleet_rlm/observability/turn_tracing.py`.
- Settings come from the selected profile's `[mlflow]` section (see [Profiles and policy](features--profiles-and-policy)). Databricks auth stays on `DATABRICKS_HOST`/`DATABRICKS_TOKEN` or the databricks CLI.
- `databricks.yml` defines the Databricks bundle for the managed deploy target.

## Entry points for modification

- Change tracing lifecycle behavior in `src/fleet_rlm/observability/mlflow_runtime.py`.
- Change configuration, sanitization, or the span processor in `src/fleet_rlm/observability/tracing.py`.
- Change per-Turn span structure or traceId handling in `src/fleet_rlm/observability/turn_tracing.py`.
- Change MLflow policy (enabled, destination, sampling, exposure) in `config/fleet.toml` per profile.

## Key source files

| File | Role |
| --- | --- |
| `src/fleet_rlm/observability/mlflow_runtime.py` | Application-owned tracing lifecycle (start/close). |
| `src/fleet_rlm/observability/tracing.py` | Configuration, sanitization, active-state gate, flush. |
| `src/fleet_rlm/observability/turn_tracing.py` | `fleet_turn` root spans and nested phase spans. |
| `src/fleet_rlm/rlm/sanitize.py` | Credential and prompt sanitization reused by tracing. |
| `scripts/validate_mlflow_tracing.py` | Emits and verifies one MLflow GenAI trace under the selected policy. |
| `databricks.yml` | Databricks Declarative Automation Bundle for the managed target. |

Related: [Profiles and policy](features--profiles-and-policy), [BYOK](features--byok), [Live verification](features--live-verification), and the [Observability system](systems--observability).
