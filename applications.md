# Applications
Active contributors: Zachary BENSALEM

Fleet RLM has two maintained application surfaces:

1. The Python FastAPI service in `src/fleet_rlm/`.
2. The pi-tui terminal in `tools/fleet-tui/`.

The service is the runtime boundary. It loads the selected TOML policy, owns
the application lifespan, composes the Daytona inventory, persists domain state,
and exposes the HTTP and SSE contracts. The terminal is an operator client: it
connects to the service and does not contain a model, provider credentials, or
Daytona runtime.

## Choose an application surface

| Need | Start here |
| --- | --- |
| Run the HTTP API or understand ASGI startup | [Backend service](applications--backend-service) |
| Start the backend and terminal together | [Fleet CLI](applications--fleet-cli) |
| Understand terminal stream validation and rendering | [Fleet TUI](fleet-tui/index.md) |
| Follow a Turn across preparation, execution, and commit | [Turn execution](features--turn-execution) |
| Inspect public routes and stream contracts | [API index](api) |

## Local commands

```bash
uv run fleet web
uv run fleet cli
uv run fleet doctor daytona
uv run fleet-rlm serve-api
```

`fleet web` and `fleet-rlm serve-api` run only the backend. `fleet cli` starts
the Daytona backend and the pi-tui client under one local supervisor. The
Daytona doctor is an explicit, disposable provider diagnostic; it is not part
of normal application startup.

## Source map

| Application concern | Full repository-root source path |
| --- | --- |
| FastAPI factory and lifespan | `src/fleet_rlm/app.py` |
| ASGI module-level app | `src/fleet_rlm/main.py` |
| CLI entrypoints | `src/fleet_rlm/cli/main.py` |
| Backend/TUI supervisor | `src/fleet_rlm/cli/supervisor.py` |
| Terminal application | `tools/fleet-tui/src/` |
