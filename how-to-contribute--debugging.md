# Debugging

## Start with the two probes

With the local services already running, compare the direct API and Vite paths. These GETs do not start a Turn.

```sh
curl -i http://127.0.0.1:8000/healthz
curl -i http://127.0.0.1:8000/readyz
curl -i http://localhost:5173/readyz
```

`/healthz` returns `{"status":"ok"}` if the process serves the route. `/readyz` requires initialized runtime state, a Daytona client object, and a successful database `SELECT 1` (`backend/src/fleet_rlm/api.py`). It does not check schema revision, sandbox creation, Volume access, model inference, or delivery of MLflow traces. If the server exits before responding, inspect the lifespan startup error: settings, stale-run reaping, optional MLflow setup, or compiled program loading can fail before traffic is accepted. For a database error, verify that the pooled and direct endpoints belong to the same intended branch and check migration state with `uv run alembic current` from `backend/`; do not try a migration against an unconfirmed target.

## Follow the symptom

| Symptom | What to inspect |
| --- | --- |
| `409` with `Session already has a running turn` | In sanitized logs or a read-only query, correlate the Session and root Run IDs, `status`, `created_at`, and `finished_at`. Neon enforces `uq_runs_one_running_root_per_session`, not a Python session lock. Startup reaps stale Runs; a conflicting chat request also attempts session-scoped reaping before retrying admission. Expired Runs are marked failed. The default age threshold is 900 seconds (`backend/src/fleet_rlm/config.py`, `backend/src/fleet_rlm/db.py`). Do not delete the Run, bypass the index, or shorten the timeout to clear an active Turn. |
| Immediate retry after **Stop** shows a conflict | The browser cancels the stream, while the backend still has to finalize the Run. The UI only retries HTTP `409` for an eligible POST after a recent stop and uses bounded backoff (`frontend/src/lib/chat-fetch.ts`). Wait for cleanup and inspect the root Run if it persists. |
| File operations return `502` or the Turn reports a workspace error | Check the Daytona credential, target, Snapshot, and Volume configuration without logging their secrets. Match the Session's stored sandbox binding to its `sessions/{session_id}` Volume subpath. A mounted Volume can hide directories from the image; the runtime initializes `/workspace/files` and `/workspace/artifacts`. Distinguish sandbox provisioning, transport or cell timeout, and code errors in `backend/src/fleet_rlm/interpreter.py`. Do not delete a live Volume or expect a prior Run's interpreter variables to survive. |
| Trace missing or incomplete | Verify `FLEET_MLFLOW_TRACKING_URI` and `FLEET_MLFLOW_EXPERIMENT` in the backend environment before startup. With `make mlflow`, the service is reachable at `http://127.0.0.1:5001` from the local host. A `daytona.python.execute` span is created only when execution has an active parent span (`backend/src/fleet_rlm/interpreter.py`). See [Tracing](how-to-monitor--tracing). |
| UI loads but API calls fail | In browser Network tools, check the request path, status, and content type. HTML returned for `/api/...` is a routing error, not a malformed AI SDK frame. A `401` can mean the token is missing in this tab; set it via **Settings → General → API Bearer Token** rather than pasting it into the console or a bug report (`frontend/src/App.tsx`). |
| Chat appears only at the end, or stops partway | Check that the `POST /api/sessions/{id}/chat` response is `text/event-stream` with `x-vercel-ai-ui-message-stream: v1`. Compare timing directly and through the proxy using an already authorized test setup. Buffering and idle timeouts can break streaming; don't replace the AI SDK transport with a custom parser. See [SSE streaming](api--sse-streaming) and [Deployment](deployment). |

Report the revision, time window, status codes, and relevant correlation IDs. Remove credentials, database URLs, bearer headers, user prompts, files, and sensitive trace inputs or outputs before sharing diagnostics.
