# Backend service

The backend service is the single FastAPI application that serves all Fleet RLM HTTP and SSE APIs. It is built by the `create_app()` factory in `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/app.py` and exposed as the ASGI object `fleet_rlm.main:app` in `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/main.py`.

## Purpose

One process runs the complete runtime inventory: Sessions, Turns, Attachments, Artifacts, Skills, workspace files, the policy settings API, and the selected Deno or Daytona Run Environment. Routes stay thin HTTP translators; runtime modules are composed once during lifespan and retrieved through `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/api/dependencies.py`.

## Key abstractions

| Abstraction | Source | Role |
| --- | --- | --- |
| `create_app()` | `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/app.py` | App factory; loads policy, wires routers, and defines the lifespan |
| `fleet` / `fleet-rlm` CLI | `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/cli/main.py` | Console entry points for `web`, `cli`, `deno`, `doctor daytona`, and `serve-api` |
| `supervise()` | `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/cli/supervisor.py` | Runs uvicorn plus the pi-tui client, waits for readiness, stops backend on TUI exit |
| `require_safe_bind_host()` | `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/cli/bind_safety.py` | Rejects non-loopback binds unless `--allow-non-loopback-bind` is passed |
| Bundled Skill catalog | `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/skills/catalog.py` | Static in-memory catalog built once at app construction |

## How it works

```mermaid
flowchart LR
    CLI[fleet / fleet-rlm CLI] -->|bind check| Bind[require_safe_bind_host]
    Bind --> Uvicorn[uvicorn fleet_rlm.main:app]
    CLI -->|cli and deno modes| Supervisor[cli/supervisor.py]
    Supervisor --> Uvicorn
    Supervisor --> TUI[pi-tui client]
    Uvicorn --> App[create_app]
    App --> Lifespan[lifespan composition]
    Lifespan --> Deno[Deno composition]
    Lifespan --> Daytona[Daytona composition]
```

1. The CLI checks the bind host first. Because the local BYOK API has no caller authentication, `require_safe_bind_host()` in `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/cli/bind_safety.py` refuses wildcard or remote addresses unless the operator passes `--allow-non-loopback-bind`.
2. Supervised modes (`fleet cli`, `fleet deno`) verify the TUI workspace, Node.js, pnpm, and port availability, check that the selected TOML profile matches the requested Run Environment, and run a database preflight for Daytona. They then launch uvicorn, poll `/openapi.json` until the backend is ready, and launch the pi-tui client with `--api-url`. Backend output goes to timestamped files under `.fleet_rlm/logs/`; a `latest.log` symlink tracks the most recent run.
3. `create_app()` rejects retired `FLEET_*` environment variables, loads runtime settings from `config/fleet.toml`, configures logging, and installs error handlers plus the OpenAPI contract before any route runs.

## Router installation

`create_app()` includes exactly nine routers, all imported from `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/api/routes/`: `turns`, `sessions`, `attachments`, `artifacts`, `skills`, `runs`, `settings`, `workspace_files`, and `volume`. There is no `/api/v1` prefix, no WebSocket surface, and no legacy chat route. Turns stream typed RuntimeEvents over SSE.

## Skill catalog

At construction time `create_app()` calls `build_bundled_skill_catalog()` and stores the static in-memory catalog on `app.state.skill_catalog`. The catalog is immutable for the process lifetime; Turn preparation resolves zero to four Skill selections against it.

## Lifespan composition

The lifespan installs exactly one composition based on `settings.run_environment`:

- `daytona` — `require_daytona_settings()` validates credentials first, then `install_daytona_composition()` builds the full fleet path, and `dispose_daytona_composition()` releases provider resources on shutdown.
- `deno` — validated by `require_deno_settings()` and installed through `install_deno_composition()` inside a local database lifespan that also opens the database engine, creates tables for SQLite, and reconciles settling Turns.

All composition state fields start as `None` on `app.state` and are cleared on shutdown by `clear_composition_state()`. See [Composition](systems--composition) for the inventory details.

## Integration points

- Policy resolution: `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/config.py` through `load_runtime_settings()`
- Observability: `configure_tracing()` is called during app construction; MLflow tracing stays fail-soft
- Generated contract: `make api-sync` owns `openapi.yaml` and the TUI generated client; run `make api-check` after contract changes

## Entry points for modification

- Add a router: create it under `src/fleet_rlm/api/routes/`, include it in `create_app()`, then run `make api-sync`.
- Add a CLI command: extend `_fleet_parser()` in `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/cli/main.py`.
- Change supervision behavior: edit `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/cli/supervisor.py`.

## Key source files

| File | Responsibility |
| --- | --- |
| `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/app.py` | App factory, lifespan, router and catalog wiring |
| `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/main.py` | ASGI target `app = create_app()` |
| `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/cli/main.py` | `fleet` and `fleet-rlm` console scripts |
| `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/cli/supervisor.py` | Backend plus TUI supervision and readiness |
| `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/cli/bind_safety.py` | Loopback bind guard |

## Related pages

- [Applications](applications)
- [Composition](systems--composition)
- [Configuration](systems--configuration)
- [Fleet-TUI](fleet-tui/index.md)
