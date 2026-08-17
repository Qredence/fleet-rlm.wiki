# Observability

Active contributors: Zachary BENSALEM, Zochory

## Purpose

`src/fleet_rlm/observability/` owns engineering-side (non-product) observability for the Fleet RLM backend: fail-soft Databricks MLflow tracing for live Turns, sanitized failure diagnostics for public transport boundaries, and, in the sibling module `src/fleet_rlm/posthog_client.py`, policy-controlled PostHog product analytics. None of this may change a Turn outcome: tracing setup, span creation, span annotation, and flush all degrade to no-ops when disabled or unavailable, and product evidence still flows through RuntimeEvents to SSE to the TUI regardless.

## Directory layout

```text
src/fleet_rlm/observability/
├── __init__.py             # re-exports FailureDiagnostic, normalize_turn_failure
├── mlflow_runtime.py       # lifespan-owned startup state machine + shutdown flush
├── tracing.py              # MLflow configuration, span sanitization, UC destinations
├── turn_tracing.py         # per-Turn fleet_turn root spans and phase spans
└── failure_diagnostics.py  # sanitized FailureDiagnostic for public boundaries

src/fleet_rlm/posthog_client.py   # policy-controlled PostHog analytics singleton
config/fleet.toml                 # [defaults.mlflow], [defaults.posthog], profile blocks
scripts/validate_mlflow_tracing.py  # operator probe that emits one GenAI trace
```

## Key abstractions

| Type / function | File | Description |
| --- | --- | --- |
| `MLflowRuntime` | `src/fleet_rlm/observability/mlflow_runtime.py` | Owns one FastAPI lifespan's MLflow startup and shutdown without a sticky process-global configured flag. |
| `MLflowRuntimeState` | `src/fleet_rlm/observability/mlflow_runtime.py` | Explicit lifecycle states: `inactive`, `starting`, `active`, `unavailable`, `closed`. |
| `configure_tracing(settings)` | `src/fleet_rlm/observability/tracing.py` | One fail-soft configuration attempt; returns whether tracing became active. |
| `_sanitize_mlflow_span(span)` | `src/fleet_rlm/observability/tracing.py` | MLflow span-processor export boundary: redacts credential keys, bounds content. |
| `_validate_experiment_trace_location(settings)` | `src/fleet_rlm/observability/tracing.py` | Preflight that raises `FleetConfigurationError` when an existing Databricks experiment is already linked to a different UC trace location. |
| `turn_trace(session_id, run_id, ...)` | `src/fleet_rlm/observability/turn_tracing.py` | Context manager opening the `fleet_turn` root span for one live Turn. |
| `turn_phase_span(name, inputs=...)` | `src/fleet_rlm/observability/turn_tracing.py` | Bounded nested span for one Turn phase; a no-op that never imports MLflow outside an active root span. |
| `annotate_trace_io(...)` | `src/fleet_rlm/observability/turn_tracing.py` | Attaches sanitized request/response previews to the active trace. |
| `normalize_turn_failure(exc)` | `src/fleet_rlm/observability/failure_diagnostics.py` | Produces a `FailureDiagnostic` (cause type, status category, sanitized message) without exposing exception text. |
| `trace_failure_category(exc)` | `src/fleet_rlm/observability/failure_diagnostics.py` | Bounded failure category (`unauthorized`, `cleanup_failed`, `timeout`, ...) for internal MLflow metadata. |
| `init_posthog(settings)` / `shutdown_posthog()` | `src/fleet_rlm/posthog_client.py` | Lifespan-owned analytics singleton; idempotent init, no-op when disabled. |
| `get_distinct_id()` | `src/fleet_rlm/posthog_client.py` | One stable per-installation identity persisted at `<data_root>/analytics-instance-id`. |

## How it works

### MLflow tracing lifecycle

`src/fleet_rlm/observability/mlflow_runtime.py` is constructed per application lifespan and started from `src/fleet_rlm/app.py`. It lazily imports `configure_tracing` from `src/fleet_rlm/observability/tracing.py`, runs it in a worker thread, and records an explicit state. On shutdown it flushes async trace logging (`flush_tracing`) only if startup succeeded; failures at either end only log and never propagate.

`configure_tracing` reads the selected TOML policy from `Settings`:

- `mlflow.tracing_enabled` gates everything (field default false; committed `[defaults.mlflow]` in `config/fleet.toml` sets it true).
- `mlflow.tracking_uri` selects the target. Bare `databricks` requires `trace_catalog`, `trace_schema`, `trace_table_prefix`, and `tracing_sql_warehouse_id`, and sets the experiment's trace destination to Unity Catalog (`mlflow.entities.trace_location.UnityCatalog`). An `http(s)` URI (for example `http://127.0.0.1:5001` in the `daytona` and `daytona-recursive` profiles) is probed with a 0.5-second socket connect first, so a dead local server never becomes the process-global tracking target.
- Databricks authentication stays outside Fleet secrets: `DATABRICKS_HOST` / `DATABRICKS_TOKEN` (or the databricks-cli keyring) are only bridged into the process environment from already-loaded dotenv values when present.
- The process-global sampler is pinned from policy (`mlflow.trace_sampling_ratio`) so an ambient `MLFLOW_TRACE_SAMPLING_RATIO` cannot change trace volume.
- `mlflow.tracing.configure(span_processors=[_sanitize_mlflow_span])` installs the export boundary that redacts credential keys, bounds strings to `trace_content_max_chars` (256 floor, 50 000 ceiling), and suppresses its own failures.
- `mlflow.dspy.autolog(log_traces=True, log_traces_from_eval=False, silent=True)` enables DSPy inference spans only, keeping compile and evaluator traces out of the live Turn experiment.

A successful attempt sets the process-global `_TRACING_ACTIVE` flag. If policy requests tracing but setup failed soft (for example a dead local tracking URI), `turn_trace` refuses to open spans so Turn code never enters MLflow's HTTP retry loop and cannot starve claim heartbeats.

### Per-Turn spans

`src/fleet_rlm/chat/turn_coordinator.py` wraps each live Turn in `turn_trace(session_id, run_id, enabled=..., expose_trace_id=...)`, which opens a `fleet_turn` root `CHAIN` span, tags it with `fleet.run_id` / `fleet.session_id`, and records app metadata. Nested work uses `turn_phase_span` (used in `src/fleet_rlm/rlm/runner.py` and `src/fleet_rlm/daytona/interpreter.py`) and `start_turn_span`; outside an active root span these are no-ops that do not even import MLflow. Runtime Events are deliberately never mirrored into MLflow as spans: a single Turn emits dozens to hundreds of events and duplicating them produced noisy zero-duration spans, so engineering observability comes from the root span, explicit phase spans, and standard DSPy autolog spans.

When policy sets `expose_trace_id = true`, the trace id surfaces on the public SSE stream only as optional `messageMetadata.traceId` on the existing `start` / `finish` chunks (`src/fleet_rlm/api/sse.py`), never as a new RuntimeEvent kind or credential-bearing payload. The trace id is read from the root span's own `request_id`, not `get_last_active_trace_id`, so a prior Turn's trace id cannot leak into the next Turn.

```mermaid
graph TD
    App["app.py lifespan"] --> RT["MLflowRuntime.start()"]
    RT --> Config["configure_tracing(settings)"]
    Config -->|fail-soft| Inactive["tracing inactive, Turn unaffected"]
    Config -->|success| Active["_TRACING_ACTIVE = true"]
    Active --> TC["TurnCoordinator.turn_trace()"]
    TC --> Root["fleet_turn root span"]
    Root --> Phase["turn_phase_span phases"]
    Root --> Autolog["mlflow.dspy.autolog spans"]
    Root --> San["_sanitize_mlflow_span export boundary"]
    San --> UC["Unity Catalog / local tracking server"]
    TC -->|traceId| SSE["SSE start/finish messageMetadata"]
```

### PostHog analytics

`src/fleet_rlm/posthog_client.py` initializes one process-wide `posthog.Posthog` client from the FastAPI lifespan, controlled by `[posthog]` policy: `enabled`, `project_token_env` (the committed default names `POSTHOG_PROJECT_TOKEN`), and `host` (committed default `https://eu.i.posthog.com`). Init is idempotent, shuts down any previous client, and is a no-op when the policy disables analytics or no token resolves, so the app always boots cleanly. Routes under `src/fleet_rlm/api/routes/` (sessions, turns, runs, artifacts, skills, settings) capture events via `get_client()` and `get_distinct_id()`. All events share one persistent per-installation identity at `<data_root>/analytics-instance-id`: the deterministic `LocalScope.user_id` would collapse every install into one PostHog user and is never used. Exception autocapture is disabled.

### Boundary rules

- Tracing and analytics are fail-soft: no tracing failure may change a Turn outcome or FastAPI shutdown.
- Benchmarks stay traceless and analytics-free: `[profiles.daytona-bench.mlflow]` and `[profiles.daytona-bench.posthog]` (and the `daytona-bench-40` pair) in `config/fleet.toml` explicitly override the on-by-default global policy with `tracing_enabled = false` / `enabled = false`.
- Span sanitation redacts any key containing a credential term, bounds strings and collections, and never attaches provider exception text (which can contain prompts, generated code, or gateway response bodies) to MLflow.

## Integration points

- `src/fleet_rlm/app.py` constructs `MLflowRuntime` and calls `init_posthog` / `shutdown_posthog` around the lifespan.
- `src/fleet_rlm/chat/turn_coordinator.py` owns `turn_trace`, `turn_phase_span`, and `annotate_trace_io` during a live Turn.
- `src/fleet_rlm/api/sse.py` adds `traceId` to `start` / `finish` chunk `messageMetadata` only when a detail carries a trace id.
- `src/fleet_rlm/observability/failure_diagnostics.py` classifies `DaytonaAdapterError` and DSPy `AdapterParseError` chains for sanitized public transport errors.
- `src/fleet_rlm/config_policy.py` exposes `posthog.enabled`, `posthog.project_token_env`, and `posthog.host` as editable non-secret policy through the loopback settings API.
- `scripts/validate_mlflow_tracing.py` is the operator probe that emits and validates one GenAI trace against the selected policy (local server or Databricks CLI auth).
- Feature narrative: [MLflow tracing](features--mlflow-tracing). Operator surface: [Operational monitoring](how-to-monitor). Turn execution: [RLM runtime](rlm-runtime/index.md).

## Entry points for modification

- Span content policy (credential keys, bounds, normalization): `src/fleet_rlm/observability/tracing.py` (`_sanitize_mlflow_value`, `_OPERATIONAL_TEXT_KEYS`, `_set_trace_content_max_chars`).
- Turn span shape (tags, metadata, failure state): `src/fleet_rlm/observability/turn_tracing.py`.
- Policy defaults per profile: `config/fleet.toml` `[defaults.mlflow]`, `[defaults.posthog]`, and per-profile overrides. Add new `Settings` fields in `src/fleet_rlm/config.py`.
- Analytics identity or capture behavior: `src/fleet_rlm/posthog_client.py`.
- Sanitized failure vocabulary: `src/fleet_rlm/observability/failure_diagnostics.py`.

## Key source files

| File | Role |
| --- | --- |
| `src/fleet_rlm/observability/mlflow_runtime.py` | Lifespan-owned MLflow startup state and shutdown flush. |
| `src/fleet_rlm/observability/tracing.py` | MLflow configuration, UC destination, span sanitization. |
| `src/fleet_rlm/observability/turn_tracing.py` | `fleet_turn` root spans, phase spans, trace-id plumbing. |
| `src/fleet_rlm/observability/failure_diagnostics.py` | Sanitized `FailureDiagnostic` for public boundaries. |
| `src/fleet_rlm/posthog_client.py` | Policy-controlled PostHog singleton and install identity. |
| `config/fleet.toml` | `[defaults.mlflow]`, `[defaults.posthog]`, per-profile overrides. |
| `scripts/validate_mlflow_tracing.py` | Operator trace-emission/validation probe. |
| `docs/how-to-guides/evaluation-optimization.md` | Databricks quality loop that consumes the traces. |
