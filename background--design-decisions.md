# Design decisions

Fleet-RLM keeps file bytes outside model prompts, coordinates Turns outside worker memory, and uses the same stream protocol as its browser SDK. These choices let the API handle one request at a time without taking ownership of long-lived Session state.

| Decision | What it buys | What to watch |
| --- | --- | --- |
| Put file bytes in a Daytona Volume and metadata in Postgres | The agent can inspect large files selectively with Python. The API can list files without scanning the remote filesystem. | File operations cross service boundaries. Follow the reconciliation and cleanup paths in `backend/src/fleet_rlm/api.py` and `backend/src/fleet_rlm/interpreter.py`. |
| Acquire a Root Run in Postgres | Another worker can enforce the same one-Turn rule without a process-local Session lock. | The lock is a persisted status, so finalization and stale-run reaping in `backend/src/fleet_rlm/db.py` matter. |
| Keep Python state per Run | Delegated work gets a fresh Execution Context while sharing the Session's Workspace. | Shared Workspace writes are still shared. Do not use interpreter variables as cross-Turn storage. See `backend/src/fleet_rlm/interpreter.py`. |
| Translate events at the HTTP boundary | `backend/src/fleet_rlm/agent.py` need not know the browser wire format. The UI uses the AI SDK protocol without a custom SSE parser. | Changes to persisted parts must remain usable on reload as well as during streaming. The mapping is in `backend/src/fleet_rlm/ui_stream.py`. |
| Keep optimization offline | GEPA and ReAnchor can be checked against a holdout before an artifact goes into serving configuration. | Keep experiment databases and labeled example sets isolated. Do not treat a better training score as a deployment signal. See `backend/src/fleet_rlm/optimize.py`. |

See [Architecture](overview--architecture) for the connected flow, [Persistence](systems--persistence) for the locking mechanism, and [SSE streaming](api--sse-streaming) for the browser contract.
