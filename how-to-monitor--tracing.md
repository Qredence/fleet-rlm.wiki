# Tracing

MLflow is an optional external service. For local development, `make mlflow` starts the Compose service, which binds `127.0.0.1:5001` on the host and stores SQLite metadata and served artifacts in a named volume. Set `FLEET_MLFLOW_TRACKING_URI=http://127.0.0.1:5001` for a backend running on the host, optionally set `FLEET_MLFLOW_EXPERIMENT` (default `fleet-rlm`), then restart the API. The API lifespan calls `mlflow.dspy.autolog()` only when the tracking URI is set. The settings status shows the configured URI and experiment, not a connectivity test.

## What gets captured

- **DSPy:** Autologging traces supported DSPy program and model calls. Inspect timings and token usage where present. The AI SDK SSE timeline and persisted Run tree are separate; don't assume a one-to-one mapping among SSE events, Run rows, and MLflow spans.
- **Daytona Python:** The interpreter adds a `daytona.python.execute` child span of type `TOOL` only when an MLflow span is already active. It records the sandbox ID, Python code, and either captured stdout or the submitted value. Cancellation marks the span `ERROR` with `daytona.execution.status=cancelled`. This is cell execution instrumentation, not a trace of every Daytona request; context initialization occurs before the cell span.
- **Offline optimization:** With tracking configured, `fleet_rlm.optimize` enables DSPy compile/eval logging and traces within an `optimize-<target>` MLflow run. It logs parameters and available metrics, and logs saved artifacts when applicable. See [Optimization](systems--optimization), the [baseline results](../../docs/evaluation-baseline.md#baseline-results), and the [GEPA outcome](../../docs/evaluation-baseline.md#gepa-outcome) for correctness, model-call, token, and timing measurements and their scope.

## Inspect a trace without over-collecting

1. Use your authorized Fleet experiment and narrow the search to the reproduction's start and end times. Cap search results and start with status, duration, span names, and token totals. For example, `scripts/fleet_workflow_baseline.py` searches one experiment from the earliest unresolved case and caps results at 500; prefer a tighter time window and smaller cap for interactive diagnosis.
2. Identify the failing or slow operation before inspecting payloads. Use one synthetic reproduction to distinguish model calls from Python cell execution; not every span exposes a token count. Don't assume the Fleet Run ID is an MLflow trace ID.
3. Treat all raw traces and offline artifacts as private. DSPy inputs/outputs, Python code, stdout, and submissions can contain prompts, file excerpts, Memory, or other sensitive data. The interpreter bounds captured stdout, but this is not redaction and does not sanitize code or submissions. Keep raw exports, row-level JSON, and fixtures out of Git; share aggregate figures or redacted summaries instead.

If a trace is absent, check that the backend was started with the intended tracking URI and experiment and that the experiment is reachable from the backend. A Daytona span also needs an active parent and a cell that reached execution. For failures before tracing begins, use [Logging](how-to-monitor--logging) and [Debugging](how-to-contribute--debugging).

**Sources:** `Makefile`, `docker-compose.yml`, `backend/src/fleet_rlm/config.py`, `backend/src/fleet_rlm/api.py`, `backend/src/fleet_rlm/interpreter.py`, `backend/src/fleet_rlm/optimize.py`, `scripts/fleet_workflow_baseline.py`, `docs/evaluation-baseline.md`.
