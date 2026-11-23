# Fleet-RLM overview

Fleet-RLM is a browser workspace for an AI agent that works with files by running Python. Upload a dataset, a PDF, or a workbook, then ask the agent to inspect or transform it. The agent can delegate parts of the task and return files you can preview or download.

## Where to start

| If you want to… | Read |
| --- | --- |
| Run the workspace locally | [Getting started](overview--getting-started) |
| See how a prompt reaches the agent and comes back | [Architecture](overview--architecture) |
| Follow a user action into the code | [Features](features) |
| Understand the backend boundaries | [Systems](systems) |
| Change and check the code | [Contributing](how-to-contribute) |
| Integrate another client | [HTTP API](api) |

## What ships

The browser app starts in `frontend/src/main.tsx` and routes through `frontend/src/App.tsx`. FastAPI in `backend/src/fleet_rlm/api.py` runs the HTTP service. `backend/src/fleet_rlm/optimize.py` is a separate, offline entry point for prompt optimization and decision calibration. The workspace needs Postgres, Daytona, and model access; MLflow is optional for interactive use.

This wiki describes the current browser-based 0.14 runtime. For vocabulary, see the [glossary](overview--glossary); for previous terminal clients and runtime designs, see [Lore](lore).
