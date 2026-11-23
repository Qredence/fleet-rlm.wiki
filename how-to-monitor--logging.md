# Logging

`make dev-backend` invokes Uvicorn from `backend/` with `--reload --port 8000`. Start with its terminal output locally, or the process logs collected by your deployment. Uvicorn's access log provides method, path, and HTTP status; Fleet uses Python's standard `logging` module for application warnings and exceptions. There is no separate Fleet log endpoint or configured structured log exporter in this startup path.

| Application log | What it tells you |
| --- | --- |
| `Daytona request failed (…)` | Logs the exception class and returns HTTP `502` with `Workspace service unavailable`. |
| `Turn … failed (…)` | Logs the root Run ID and exception class. The client receives a generic SSE error; a streamed request may already have returned HTTP `200` headers. |
| `Could not finalize turn … (…)` | Logs a persistence/finalization failure. The API attempts to record a terminal status if the Turn was not already finalized. |
| `Memory consolidation failed for … (…)` | Logs a post-response background step failure. A completed Turn is not evidence that Memory consolidation succeeded. |
| `Could not delete Daytona sandbox … for deleted session … (…)` | Logs non-404 Daytona cleanup failures after the Session deletion was committed. |
| `Could not store installed Skill` | Logs an exception with a traceback for a filesystem error during skill installation. |

The API uses a module logger (`fleet_rlm.api`); the deployment's Python/Uvicorn logging configuration controls what is emitted and retained. Offline optimization uses its own module logger (`fleet_rlm.optimize`), including a warning if teardown fails while handling an earlier optimization error. Tracebacks and IDs can reveal infrastructure details: limit access and redact before sharing. Do not enable verbose dependency logs or attach raw request bodies just to reproduce a failure.

For a failed Turn, check the stream's terminal result as well as the HTTP status, then correlate the warning by time and, if available, root Run ID. Inspect the persisted Run status before retrying; a disconnected or expired Run may end in a different state than the HTTP access line suggests. A `409` can mean a root Turn is already active, not a worker outage. Stale runs are reaped at startup and on a conflicting Turn admission attempt, not by a periodic monitor.

**Sources:** `Makefile`, `backend/src/fleet_rlm/api.py`, `backend/src/fleet_rlm/db.py`, `backend/src/fleet_rlm/optimize.py`.

See [Persistence](systems--persistence) for Run states, [Tracing](how-to-monitor--tracing) for execution detail, and [Debugging](how-to-contribute--debugging) for local triage.
