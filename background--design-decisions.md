# Design decisions

The load-bearing rules of the fleet-rlm backend, why each one exists, and where the evidence lives. These are enforced invariants, not suggestions: `docs/agent-harness/architecture-invariants.md` states that a change violating one must remediate the code or update the document and its automated check in the same patch.

## One CommittedTurn is the sole replay source

A Turn's durable record is the `CommittedTurn` built by `TurnLifecycle.finish()` in `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/chat/turn_lifecycle.py` and validated in `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/sessions/committed_turn.py` (`CommittedTurnValidationError`, strict JSON checking). Session history, replay, and the TUI reload path all read from committed Turns and nothing else. This is why failure produces exactly one sanitized terminal event and no history advance: only a successful atomic commit may move the record forward.

## transition_claim is the shared pure claim policy

Turn claim persistence has exactly one typed operation, `transition_claim()`. Its command and state policy is pure logic shared by the in-memory and SQL adapters, so tests exercise the same policy the live PostgreSQL path uses. Evidence: `transition_claim` appears in `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/chat/turn_lifecycle.py` and `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/persistence/repositories/turns.py` (the largest persistence module at 809 lines). Successful commit and cancellation stay separate operations.

## Daytona SDK confined to daytona/

All Daytona SDK imports live under `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/daytona/`. Raw provider calls and exceptions never cross that boundary into routes or public events; the subpackage owns provider-error normalization. This is what makes the Deno runtime (real LM plus stock DSPy Deno/Pyodide, no Sandbox) possible as a first-class public environment.

## DSPy private-protocol knowledge confined to two modules

The runtime relies on private RLM internals of pinned `dspy==3.3.0b1`. All construction and usage knowledge sits in `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/rlm/dspy_contract.py` (615 lines) and `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/rlm/dspy_interpreter_contract.py`. When the pin eventually moves, the blast radius is two files, not the codebase.

## Exactly one composition inventory per lifespan

`app.create_app()` in `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/app.py` installs the FastAPI shell plus the static bundled Skill catalog; the FastAPI lifespan installs one complete Deno or Daytona runtime inventory through `composition/`. Routes retrieve composed modules and never construct stores, engines, LMs, or provider clients.

## Alembic owns the live schema

Live PostgreSQL startup never calls `create_all`. Schema evolution goes through one canonical Alembic baseline (`alembic.ini`); `create_tables` is restricted to explicit SQLite test and offline helpers. This came out of the clean-backend exit-bar restoration at commit `71e79271` (2026-07-13, "Restore clean-backend exit-bar invariants"), where the parallel foundation package was cut over and dual-serve paths removed.

## Fail-soft observability

Databricks MLflow tracing is engineering observability, not product surface. It is controlled by the selected TOML profile, opens a `fleet_turn` root span per live Turn, and never blocks or breaks execution when the tracing backend is unavailable. Product evidence stays on the RuntimeEvents to SSE to TUI path.

## Append/update-only Session Workspace

Daytona Session Workspace supports list, stat, read, write with overwrite, and append, but no delete Tool. Direct Workspace Artifact publication only stages a private candidate; Artifact Candidates become durable only through byte promotion plus atomic Turn Commit. Bytes precede metadata: orphan bytes may be garbage-collected, but uncommitted rows or public success claims are forbidden.

## Sanitized closed errors

Failure produces exactly one sanitized terminal event. Raw `str(exc)`, stack traces, credentials, and Daytona or provider internals never reach API clients; workspace and memory events expose relative paths, counts, sizes, and status, never file contents, provider paths, or raw failures.

## BYOK profile-only env naming

Runtime policy comes from `config/fleet.toml`; `[config] default_profile` selects a profile and only the environment variables that profile explicitly references may supply secrets or endpoints. The ambient `FLEET_CONFIG_PROFILE` and `FLEET_RUN_ENVIRONMENT` selectors are ignored. This keeps the Bring-Your-Own-Key model honest: server-level secrets are never exposed to authenticated users, and configuration has exactly one source of truth (see [systems/configuration.md](systems--configuration)).

## Generated artifacts via make api-sync only

`openapi.yaml` and `tools/fleet-tui/src/generated/openapi.ts` are regenerated by `make api-sync` and verified by `make api-check`. Hand edits are forbidden because the two files must stay bit-consistent with the FastAPI routes that produce them.

## ADR 0003: composition gated on evaluation evidence

The repo's only ADR, `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/docs/adr/0003-dspy-program-composition.md` (status: Accepted), rules that Fleet executes one fresh native `dspy.RLM` per Turn and may introduce a custom DSPy Module only when evaluation evidence exists: a stable multi-stage workflow, a representative dataset, a measurable metric, a recorded native-RLM baseline, and a Module that does not own persistence, authorization, Artifact publication, or Turn claims. Commit `ca3d53af` ("feat(rlm): type the DSPy startup boundary") implements the typed input boundary this ADR requires, treating Signature typing as an anti-corruption boundary rather than a second execution layer.

## Related

- [Architecture](overview--architecture) for the system these decisions shape
- [Pitfalls](background--pitfalls) for what breaks when they are ignored
- [Lore](lore) for the narrative history behind them
