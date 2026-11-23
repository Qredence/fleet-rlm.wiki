# Migration context

The November 2026 cutover changed how contributors start Fleet-RLM, where Turns run, and how clients receive output. This page maps older mental models to entry points in 0.14.

| Looking for | Start here in 0.14 |
| --- | --- |
| Terminal launcher or browser-wrapped Textual client | Run the two Make targets in [Getting started](overview--getting-started). The interactive client is the React SPA in `frontend/src/main.tsx` and `frontend/src/App.tsx`. |
| A long-lived Session runtime or Sandbox lease manager | Read `backend/src/fleet_rlm/db.py` for the durable Session binding and Root Run lock, then `backend/src/fleet_rlm/interpreter.py` for remote lifecycle and interpreter behavior. |
| The old chat event wire format | Use the chat endpoint in `backend/src/fleet_rlm/api.py` and AI SDK response parts from `backend/src/fleet_rlm/ui_stream.py`. |
| Embedded MLflow supervision | Start the separate service in `docker-compose.yml` or supply an external tracking URI. |
| The old optimization entry points | Use `python -m fleet_rlm.optimize` in `backend/src/fleet_rlm/optimize.py` against an isolated Neon branch. |

The deletion list in `docs/phases/PHASE-5-OPTIMIZE-CUTOVER.md` is the record of intended legacy removal. For current API behavior, see [Endpoints](api--endpoints). Do not assume an older client or database can be dropped in unchanged.
