# How to monitor

Start with the HTTP probes and server logs. Use optional MLflow traces when you need to see what the model or an interpreter cell did. The browser's streamed Turn timeline is user-facing output, not a replacement for either signal.

| Question | Where to look |
| --- | --- |
| Is the API process responding? | `GET /healthz` returns `{"status":"ok"}` without checking dependencies. |
| Can the worker query Postgres? | `GET /readyz` checks that the worker has a Daytona client object and can execute `SELECT 1`. It does not contact Daytona, invoke models, or query MLflow. |
| Why did a request or Turn fail? | [Logging](how-to-monitor--logging) explains Uvicorn request logs and the API lifecycle warnings. |
| Where did time go during model or Python execution? | [Tracing](how-to-monitor--tracing) explains what optional MLflow instrumentation records and how to inspect it safely. |
| How has correctness, token usage, or timing been measured? | The [evaluation baseline](../../docs/evaluation-baseline.md#baseline-results) describes offline DSPy comparisons and separate live workflow evaluations. These are point-in-time results, not service SLIs. |

The repository provides probes, logs, and optional tracing; it does not ship a production dashboard or alert policy. For local reproduction, see [Debugging](how-to-contribute--debugging).

**Sources:** `backend/src/fleet_rlm/api.py`, `Makefile`, `docker-compose.yml`, `docs/evaluation-baseline.md`.
