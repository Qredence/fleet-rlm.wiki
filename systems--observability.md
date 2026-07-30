# Observability

Fleet RLM adds fail-soft MLflow tracing for engineering debugging, configured from the selected TOML profile. Tracing never changes Turn outcomes: when MLflow is missing or misconfigured, the backend continues with traces disabled.

## Purpose

The observability layer answers "what did the system do during this Turn" for engineers, separate from product evidence. Product evidence is the typed `RuntimeEvent` stream projected over SSE to clients; engineering tracing is the optional MLflow span tree recorded alongside a live Turn.

## Key abstractions

- **Configuration**: `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/observability/tracing.py` exposes `configure_tracing(settings)`. Policy gates live on the TOML profile: `mlflow.tracing_enabled` (master switch, default off), `mlflow.experiment_name`, `mlflow.tracking_uri`, and `mlflow.expose_trace_id`. The tracking URI may point at a local MLflow server (for example `http://127.0.0.1:5001`, experiment `fleet-rlm`) or at `databricks`, which additionally requires the Unity Catalog trace settings `mlflow.trace_catalog`, `mlflow.trace_schema`, `mlflow.trace_table_prefix`, and `mlflow.tracing_sql_warehouse_id`.
- **Span model**: `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/observability/turn_tracing.py` opens one root `fleet_turn` span per live Turn via the `turn_trace` context manager, with nested bounded phase spans from `start_turn_span` / `turn_phase_span`. `annotate_trace_io` writes redacted request and response previews to the root span so MLflow LLM judges (Safety, Completeness, RelevanceToQuery) can read inputs and outputs without parsing every span.
- **Failure diagnostics**: `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/observability/failure_diagnostics.py` provides `normalize_turn_failure` (closed `FailureDiagnostic` with `cause_type`, `provider_status_category`, sanitized message) and `trace_failure_category` for bounded failure labels. DSPy `AdapterParseError` is classified explicitly as `adapter_parse_error`; provider failures are classified through Daytona's `classify_provider_error` without leaking exception text.

## How it works

```mermaid
flowchart LR
    Settings[Selected TOML profile] -->|tracing_enabled| Configure[configure_tracing]
    Configure -->|mlflow.dspy.autolog, traces off| MLflow[MLflow tracking]
    Turn[Live Turn] --> Root[fleet_turn root span]
    Root --> Phase[Nested phase spans]
    Root --> IO[annotate_trace_io redacted request and answer]
    Root -->|policy exposes| TraceId[traceId on SSE start and finish metadata]
```

Setup is guarded in layers. `configure_tracing` runs once, skips silently when disabled, warns and continues when required settings are missing, probes a local HTTP tracking server with a 0.5 second connection timeout so app startup never stalls, and validates the Databricks experiment's Unity Catalog trace destination before `set_experiment` so a mismatch surfaces as a clear `FleetConfigurationError`. DSPy autolog is enabled with `log_traces=False`, because Fleet owns its own bounded, redacted spans; DSPy's default tracing would record full prompts, generated code, tool arguments, and provider responses.

At Turn time, `turn_trace` sets the `fleet.run_id` and `fleet.session_id` tags plus the session metadata on the trace, then yields a `TraceHandle`. All attached values stay bounded: strings are sanitized and capped at 1000 characters, and mappings and sequences keep at most 32 entries (`_trace_value` in `turn_tracing.py`). Phase spans gate on a context flag so tracing-disabled Turns never import MLflow. All annotation failures log at debug or warning level and continue; tracing exceptions must not turn into Turn failures.

## traceId exposure policy

`current_turn_trace_id()` returns the active trace id only when the profile enables `mlflow.expose_trace_id`. When exposed, `traceId` may appear only in three places:

1. Optional `messageMetadata` on the existing SSE `start` and `finish` chunks (see [SSE stream](api--sse-stream)).
2. TUI status display.
3. Durable assistant UI metadata on the committed turn.

It is never a new `RuntimeEvent` kind and never carried in a credential-bearing payload. Databricks authentication stays outside Fleet secrets: `DATABRICKS_HOST` and `DATABRICKS_TOKEN` environment variables or the databricks-cli keyring, bridged from dotenv values only when absent from the process environment.

## Validation script

`/Volumes/SSD-T7/qredence-environnement/fleet-rlm/scripts/validate_mlflow_tracing.py` checks that the configured tracking server and experiment are reachable and correctly linked, giving a fast preflight before relying on traces for debugging.

## Entry points for modification

- Change what gets traced per phase: edit the `turn_phase_span` call sites in `chat/turn_coordinator.py` and the bounding rules in `turn_tracing.py`.
- Change exposure policy: adjust the profile keys read in `tracing.py` and the projection in `api/sse.py`.
- Classify a new failure source: extend `normalize_turn_failure` in `failure_diagnostics.py`.

## Key source files

- `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/observability/tracing.py`
- `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/observability/turn_tracing.py`
- `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/observability/failure_diagnostics.py`
- `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/scripts/validate_mlflow_tracing.py`

## See also

- [SSE stream](api--sse-stream)
- [Turn pipeline](turn-pipeline/index.md)
- [Debugging](how-to-contribute--debugging)
