# Pitfalls

The known ways to break fleet-rlm. Each entry names the trap, the file evidence, and what happens if you ignore it. Most of these are consequences of the rules in [design decisions](background--design-decisions).

## Bumping dspy casually

`dspy==3.3.0b1` in `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/pyproject.toml` is an exact pre-release pin. The inline comment explains: 3.3.0b1 adds `SandboxSerializable` (#9411) used for native RLM large-input handling, and the runtime relies on private RLM internals. Bumping without revalidating `rlm/dspy_contract.py` and `rlm/dspy_interpreter_contract.py` can silently change interpreter behavior. `.github/workflows/check-dspy-pin.yml` runs as a watchdog against accidental drift; there is no reason to fight it.

## Writing max_iters instead of max_iterations

Under pinned DSPy 3.3.0b1 the RLM parameter is `max_iterations`, not `max_iters` (see its use in `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/rlm/runner.py` line 627). Code, docs, or prompts using the old name either fail or silently do not bound the loop.

## Relying on ambient selector environment variables

`FLEET_CONFIG_PROFILE` and `FLEET_RUN_ENVIRONMENT` are silently ignored. Only `config/fleet.toml` and `[config] default_profile` select runtime policy, and only environment variables a profile explicitly references supply values. Your export does nothing, the app starts with the TOML profile, and you spend an hour debugging the wrong configuration. This fail-closed behavior is deliberate.

## Expecting startup to migrate the database

Live PostgreSQL startup never calls `create_all` and never runs migrations. Startup against an unmigrated database fails. Run Alembic upgrades first; `alembic check` against an upgraded empty database is the drift gate.

## Setting retired FLEET_* variables

`create_app()` in `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/app.py` runs `_reject_retired_environment_variables()`: if any name in `_RETIRED_ENVIRONMENT_VARIABLES` is present in `os.environ`, startup raises `ValueError("retired Fleet environment variable(s): ...")`. Old `.env` files break the process rather than being ignored.

## Assuming workspace overwrite is atomic

Daytona volume backends that reject atomic `os.replace` fall back to a non-atomic overwrite: if only the file `fsync` fails after the copy, the new content is kept. A crash mid-write can leave torn state on such backends; readers see whatever was last flushed, and memory appends against torn state fail closed.

## Assuming memory appends are coordinated across processes

`MEMORIES.md` append serialization is process-local. Two Fleet processes writing to the same mounted workspace volume are not coordinated, so concurrent cross-process append is not guaranteed. The invariant document notes the live cross-Sandbox, cross-Session proof is gated and has not been run. Running a second Fleet instance against a shared volume risks interleaved or lost memory records.

## Leaking str(exc) to clients

Sanitize prepare, startup, and provider errors. Returning a raw exception string, stack trace, or Daytona or provider detail through the API leaks credentials and internals, and violates the sanitized-closed-error rule: failure must produce exactly one sanitized terminal event.

## Reaching for litellm directly

Application code goes through `dspy.LM` for provider access. `litellm` exists in the tree only as a DSPy transitive dependency, pinned with a uv override floor (`>=1.87.0`) purely to clear CVEs. Importing it from `src/` adds an unowned second path to providers and bypasses the contract modules.

## Sharing interpreters across Runs

A fresh custom interpreter is constructed per Turn (Daytona) or `interpreter=None` (Deno); the Interpreter Lease is held through finalization and released during coordinator cleanup. Sharing an interpreter across Runs, or across concurrent Turns, leaks state between Sessions and breaks the isolation the Telemetry-free Deno path relies on.

## Related

- [Design decisions](background--design-decisions) for the rules behind each trap
- [Patterns and conventions](how-to-contribute--patterns-and-conventions) for the safe habits that avoid them
- [Configuration system](systems--configuration) for the profile model referenced above
