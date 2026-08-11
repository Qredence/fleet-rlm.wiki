# MLflow tracing
Active contributors: Zachary BENSALEM

MLflow is optional engineering observability for product Turns. The
authoritative operator evidence remains the Runtime Event → SSE → pi-tui
pipeline; MLflow does not replace durable replay or expose a second product
stream.

## What happens

When the selected TOML profile enables tracing, FastAPI lifespan starts
`MLflowRuntime`. It configures the policy-selected tracking URI and experiment,
installs DSPy autologging for inference, configures asynchronous export and
sampling, and installs the sanitizing span processor. A live Turn then opens a
`fleet_turn` root span with bounded Session/Run metadata and nested phase
spans. Shutdown flushes pending async exports after composition cleanup.

Tracing is fail-soft:

- disabled policy produces no MLflow import or trace;
- missing destination settings marks tracing unavailable;
- an unavailable local tracking server is skipped without entering a retry loop;
- import, setup, export, and shutdown failures are logged and do not fail the
  Turn; and
- an intentional Unity Catalog trace-location mismatch is surfaced as a
  configuration error so operators can correct the policy.

## Trace identity and content

With `mlflow.expose_trace_id = true`, the active root trace ID may be attached
to existing SSE `start` and `finish` message metadata. It is optional and
never becomes a Runtime Event. If tracing is inactive or exposure is disabled,
the metadata is absent.

Readable request/response previews are bounded by
`mlflow.trace_content_max_chars` (default 10,000). The export sanitizer
redacts credential-like keys, bounds maps/lists and nesting, sanitizes public
text, and replaces unsupported objects with type names. Provider credentials,
private filesystem paths, raw exceptions, and unbounded generated content do
not cross the MLflow boundary.

Managed Databricks auth follows `DATABRICKS_HOST`/`DATABRICKS_TOKEN` or the
Databricks CLI. The Fleet profile declares only the experiment, trace catalog,
schema, table prefix, and warehouse environment names. It never copies the
AI-provider key into public Turn data.

## Profile behavior

| Profile family | Tracking URI | Default behavior |
| --- | --- | --- |
| `daytona`, `daytona-recursive` | `http://127.0.0.1:5001` | Tracing enabled, experiment `fleet-rlm` |
| `daytona-managed` | `databricks` | Requires all managed MLflow environment references |
| `daytona-bench`, `daytona-bench-40` | Policy override | Tracing disabled to keep benchmarks traceless |

Tracing uses the selected policy, not ambient `MLFLOW_TRACKING_URI` or
`MLFLOW_TRACE_SAMPLING_RATIO`. The committed default samples all traces and
exports asynchronously; operators can change those non-secret policy values
through the loopback Settings API for the next restart.

## Source map

| Concern | Full path |
| --- | --- |
| Configuration and sanitizer | `src/fleet_rlm/observability/tracing.py` |
| Lifespan state | `src/fleet_rlm/observability/mlflow_runtime.py` |
| Turn root/phase spans | `src/fleet_rlm/observability/turn_tracing.py` |
| MLflow policy | `config/fleet.toml` |
| Lifecycle contract | `tests/contracts/backend/test_mlflow_lifespan.py` |
| Sanitization/config tests | `tests/unit/backend/test_mlflow_tracing_config.py` |

See [observability](systems--observability),
[profiles and policy](features--profiles-and-policy), and
[SSE stream](api--sse-stream).
