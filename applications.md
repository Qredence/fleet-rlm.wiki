# Applications

fleet-rlm ships two deployable surfaces: a FastAPI backend service that runs the Recurrent Language Model (RLM) workbench over HTTP and SSE, and a pi-tui terminal client that connects to it. The backend lives under `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/`; the terminal client lives under `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/tools/fleet-tui/`.

## The two surfaces

| Application | Location | Role |
| --- | --- | --- |
| Backend service | `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/` | FastAPI app exposing Sessions, Turns, Attachments, Artifacts, Skills, workspace files, and settings over HTTP and SSE |
| Terminal client | `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/tools/fleet-tui/` | pi-tui based TUI that streams Turns from the backend over SSE |

## How they start

The CLI entry points are defined in `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/cli/main.py`:

- `uv run fleet cli` starts the Daytona backend and the pi-tui client under one supervisor.
- `uv run fleet deno` starts the Deno backend and the pi-tui client under one supervisor.
- `uv run fleet web` starts only the backend, using the profile selected in `config/fleet.toml`.
- `uv run fleet-rlm serve-api` starts only the backend, the same as `fleet web`.
- `uv run fleet doctor daytona` runs opt-in provider diagnostics and exits.

Supervised modes launch uvicorn against the ASGI target `fleet_rlm.main:app` from `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/main.py`, wait for readiness, then launch the TUI. Backend logs are written under `.fleet_rlm/logs/`, and the supervisor stops the backend when the TUI exits.

## Pages

- [Backend service](applications--backend-service) — app factory, router installation, lifespan composition, and bind safety
- [Fleet-TUI](fleet-tui/index.md) — terminal client

## Related pages

- [Architecture](overview--architecture)
- [Getting started](overview--getting-started)
