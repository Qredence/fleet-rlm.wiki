# Applications
Active contributors: Zachary BENSALEM, Zochory

Fleet RLM ships three deployable units. The backend service is a FastAPI + SSE application built by `src/fleet_rlm/app.py` `create_app()`: it holds the HTTP contract, the static bundled Skill catalog, and a lifespan that installs exactly one runtime composition (Daytona production or a private credential-free testing inventory). The Fleet CLI (`src/fleet_rlm/cli/`) is the operator entry point installed by `pyproject.toml` `[project.scripts]`: it launches the backend under uvicorn, supervises the backend plus pi-tui together as the `fleet cli` daily-driver, guards against unauthenticated non-loopback binds, and runs the opt-in `fleet doctor daytona` provider probe. The pi-tui terminal client (`tools/fleet-tui/`, TypeScript, Node 22.19+, pnpm) is the maintained interactive frontend; the previous web UI was removed, so this trio is the full supported surface.

| Page | Unit | Runtime |
| --- | --- | --- |
| [Backend service](applications--backend-service) | `fleet_rlm` FastAPI application on port 8000 | Python 3.11–3.13, uv |
| [Fleet CLI](applications--fleet-cli) | `fleet` / `fleet-rlm` console scripts | Python, uvicorn supervisor |
| [Terminal client](fleet-tui/index.md) | `tools/fleet-tui/` pi-tui client | Node 22.19+, pnpm |

Related pages: [HTTP + SSE API](api) documents the routes the backend serves, and [Runtime composition](systems--composition) documents the inventory the backend lifespan installs.
