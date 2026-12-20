# How to monitor

Fleet-RLM runs as a service with structured application logs, MLflow tracing for turns and optimization jobs, and a browser-visible activity timeline. This page is the index; details are in [Logging](how-to-monitor--logging) and [Tracing](how-to-monitor--tracing).

## What exists in the repository

| Signal | Where it lives | How to read it |
| --- | --- | --- |
| Application logs | Python `logging` loggers across `backend/src/fleet_rlm/`; Uvicorn access log filtered by `chatgpt_plan.CallbackLogFilter` | Process stdout/stderr from `make dev-backend` or `fleet-rlm serve` |
| MLflow traces | `backend/src/fleet_rlm/tracing.py` with `FLEET_MLFLOW_TRACKING_URI` and `FLEET_MLFLOW_EXPERIMENT` | MLflow UI (`make mlflow`) or trace links in the chat |
| Turn activity timeline | `backend/src/fleet_rlm/activity.py` streamed via `backend/src/fleet_rlm/ui_stream.py` and persisted in `runs.ui_parts` | Browser Activity panel or `GET /api/sessions/{id}/runs/{run_id}/trace` |
| Optimization job progress | `optimization_jobs` progress/log columns and the `/events` SSE stream | Optimization page or `GET /api/optimizations/jobs/{job_id}` |
| Health probes | `backend/src/fleet_rlm/api.py` | `GET /healthz`, `GET /readyz` |

There is no built-in metrics exporter, dashboard, or alerting stack in the repository. Metrics and alerting pages would be empty and are intentionally omitted. [Logging](how-to-monitor--logging) and [Tracing](how-to-monitor--tracing) carry the actual content.

## Related pages

- [Logging](how-to-monitor--logging)
- [Tracing](how-to-monitor--tracing)
- [Debugging](how-to-contribute--debugging)
- [Evaluation](systems--optimization)
