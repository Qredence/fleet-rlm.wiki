# Systems

**Active contributors:** Zachary BENSALEM

Fleet-RLM separates the browser, request handling, durable state, and code execution. The React workspace streams Turns from a stateless FastAPI API; Neon coordinates and records them, while Daytona runs Python against persistent Session files. Skills and Memory influence live Runs, but optimization happens offline.

| System | Responsibility | Key source |
| --- | --- | --- |
| [Agent runtime](systems--agent-runtime) | Bounded DSPy RLM, recursive Runs, and execution events | `backend/src/fleet_rlm/agent.py`, `backend/src/fleet_rlm/api.py` |
| [Sandboxes](systems--sandboxes) | Session Volume and fresh Python context per Run | `backend/src/fleet_rlm/interpreter.py` |
| [Persistence](systems--persistence) | Five Postgres tables and the Root Run lock | `backend/src/fleet_rlm/db.py` |
| [Web client](systems--web-client) | Routed React workspace and native AI SDK streaming | `frontend/src/App.tsx`, `frontend/src/hooks/use-session-chat.ts`, `backend/src/fleet_rlm/ui_stream.py` |
| [Skills](systems--skills) | Catalog, reviewed installation, and per-Turn selection | `backend/skills/`, `backend/src/fleet_rlm/skills.py` |
| [Optimization](systems--optimization) | Offline GEPA compilation and ReAnchor calibration | `backend/src/fleet_rlm/optimize.py`, `scripts/gepa_pilot.py` |

See [Architecture](overview--architecture) for the request path, [Memory](features--memory) for knowledge recall and review, and [Tracing](how-to-monitor--tracing) for optional MLflow observability.
