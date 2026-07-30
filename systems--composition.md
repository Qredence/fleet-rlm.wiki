# Composition

Composition assembles the complete runtime inventory for one Run Environment during FastAPI lifespan and tears it down on shutdown. The code lives in `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/composition/` and installs exactly one of Deno, Daytona, or an explicitly injected private-test inventory per process.

## Purpose

Routes never construct stores, engines, LMs, or provider clients. Instead the lifespan runs one installer that attaches every adapter to `app.state`, and routes retrieve composed modules through `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/api/dependencies.py`. Installation is fail closed: any missing credential, snapshot, or executable stops startup before provider resources are created.

## Directory layout

| File | Role |
| --- | --- |
| `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/composition/common.py` | Shared state fields, local inventory installer, storage adapters, RLM options projection |
| `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/composition/deno.py` | Deno/Pyodide composition installer and `require_deno_settings()` |
| `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/composition/daytona.py` | Daytona composition, `require_daytona_settings()`, disposal, orphan cleanup |
| `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/composition/testing.py` | Credential-free deterministic composition for private tests; never installed by lifespan |

## Key abstractions

| Abstraction | Source | Role |
| --- | --- | --- |
| `COMPOSITION_STATE_FIELDS` | `composition/common.py` | The 15 `app.state` attribute names every composition owns |
| `LocalCompositionHandles` | `composition/common.py` | Process-owned adapters returned by Deno and test installers |
| `DaytonaCompositionHandles` | `composition/daytona.py` | Daytona resources, gateway, coordinator, and services |
| `install_local_inventory()` | `composition/common.py` | Shared wiring for session catalog, turn state store, lifecycle, coordinator, cleanup |
| `clear_composition_state()` | `composition/common.py` | Resets every state field to `None` on shutdown or rollback |

## How it works

```mermaid
flowchart TD
    Lifespan[create_app lifespan] -->|run_environment daytona| ReqD[require_daytona_settings]
    Lifespan -->|run_environment deno| ReqN[require_deno_settings]
    ReqD --> InsD[install_daytona_composition]
    ReqN --> LocalDB[local DB lifespan]
    LocalDB --> InsN[install_deno_composition]
    InsD --> State[app.state fields set]
    InsN --> State
    State --> Routes[api/dependencies.py]
    Lifespan -->|shutdown| Dispose[dispose and clear_composition_state]
```

Selection is driven by `settings.run_environment` in `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/app.py`. Validation happens first: `require_daytona_settings()` checks the Daytona API key, snapshot, LLM credentials, Databricks base URL, and database URL; `require_deno_settings()` checks LLM credentials and the `deno` executable. Failures raise `CompositionError` before any Sandbox or interpreter lease exists.

### The three installers

- `install_daytona_composition()` builds the full fleet path: one process-scoped `AsyncDaytona`, the workspace Volume gateway, Attachment and Artifact services, Turn preparation, the `TurnCoordinator`, and a startup reconciliation pass that fences settling Turns with a bounded timeout.
- `install_deno_composition()` builds the reduced local path: model bundle from `rlm/lm_factory.py`, local Attachment catalog, `DenoTurnPreparation`, and an `RLMFactory`. DSPy then creates its default Deno/Pyodide interpreter per Turn.
- `composition/testing.py` provides a private deterministic composition (`TestingLM`, `TestingInterpreter`, `TestingRunSink`) that tests inject through the `_composition_installer` parameter of `create_app()`. The lifespan never selects it.

### Option projection

`rlm_options()` and `recursive_rlm_options()` in `common.py` project `Settings` onto the native DSPy RLM budget contract (`max_iterations`, `max_llm_calls`, `max_output_chars`) and onto the bounded recursive child-RLM contract.

## Disposal

On shutdown the lifespan drains the `TurnCleanupSupervisor` for up to 30 seconds, calls `clear_composition_state()` to null every state field and set `composition_ready = False`, then disposes the database engine. Daytona runs `dispose_daytona_composition()`, which closes the workspace gateway and the provider resources, re-raising the first disposal error unless errors are suppressed during rollback.

## Integration points

- Lifespan dispatch: `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/app.py`
- Turn pipeline modules installed here: `TurnCoordinator`, `TurnLifecycleService`, `TurnCleanupSupervisor` from `chat/`
- Config policy service attached to `app.state.config_policy` for the settings API

## Entry points for modification

- Add a composition-owned adapter: extend `COMPOSITION_STATE_FIELDS` and set it in the installers and `clear_composition_state()`.
- Add a Run Environment: create an installer module under `composition/` and dispatch it from the lifespan in `app.py`.

## Key source files

| File | Responsibility |
| --- | --- |
| `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/composition/common.py` | State fields, local inventory, option projection |
| `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/composition/deno.py` | Deno composition |
| `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/composition/daytona.py` | Daytona composition and disposal |
| `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/composition/testing.py` | Test-only deterministic composition |
| `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/app.py` | Lifespan that selects and disposes one composition |

## Related pages

- [Backend service](applications--backend-service)
- [Configuration](systems--configuration)
- [Architecture](overview--architecture)
