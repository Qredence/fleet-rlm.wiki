# Migration context
Active contributors: Zachary BENSALEM


Fleet RLM reached its current RLM-native shape by removing surfaces, not by adding them. Between roughly May and August 2026 the project dropped the hosted web stack, the legacy transport, a parallel foundation package, and several ad-hoc mechanisms, and replaced each with a narrower, more contract-bound option. This page lists the removed surfaces, what replaced them, and the git-verified dates where the commit log is explicit. The narrative arc lives in [Lore](lore); this page is the concrete inventory.

```mermaid
flowchart LR
    WEB[Web frontend] --> TUI[pi-tui terminal client]
    V1[/api/v1 + WebSocket + legacy chat/] --> SSE[AI SDK UI v1 over SSE]
    HOST[AUTH_MODE=neon hosted auth] --> BYOK[Local BYOK scope]
    PARA[Parallel foundation package] --> CANON[Canonical RLM-native backend]
    CLS[Classic terminal renderer] --> TUI
    SCHEMA[Ad-hoc schema management] --> ALEM[Canonical Alembic baseline]
    MEM[Legacy root MEMORIES.md] --> WSM[memory/MEMORIES.md]
    NODEL[no-delete invariant] --> WS7[WS-7 delete/edit tools]
```

## Web frontend removed, pi-tui became the client

The hosted web frontend was replaced by the TypeScript pi-tui terminal client. The clearest dated marker is commit `754effdb6` on **2026-07-13**, "feat: Replace web frontend with terminal client". The maintained client now lives at `tools/fleet-tui/`, and the only renderer is pi-tui (`@earendil-works/pi-tui@0.84.0`). The classic terminal renderer did not survive either; pi-tui is the only renderer.

**Replacement.** `tools/fleet-tui/`, a terminal client that owns no model, provider key, or sandbox and consumes the HTTP/SSE contract.

## `/api/v1`, WebSocket execution, and legacy chat removed

The legacy top-level chat, the `/api/v1` routes, and WebSocket execution were removed from the canonical backend. Today there is no `/api/v1`, no WebSocket execution, no dual-serve, and no legacy migration path. The only public transport is AI SDK UI v1 over SSE via `src/fleet_rlm/api/sse.py`. The `src/fleet_rlm/api/routers/optimization` and `src/fleet_rlm/api/routers/ws` directories are present but empty.

**Replacement.** The single SSE transport and the single turn endpoint, `POST /api/sessions/{session_id}/turns`, which requires an `Idempotency-Key`. See [Turn pipeline](systems--turn-pipeline).

## Hosted `AUTH_MODE=neon` mode removed

The hosted `AUTH_MODE=neon` mode with per-tenant Fernet-at-rest BYOK encryption and workspace-scoped runtime settings was removed from the canonical backend. It was part of the platform reset: hosted authentication surfaces do not survive. Removal dates appear to be spread across May through July rather than a single atomic delete.

**Replacement.** The local BYOK scope in `src/fleet_rlm/api/local_scope.py` uses one deterministic process-local User and Workspace and accepts no Authorization or synthetic identity headers. See [Design decisions](background--design-decisions).

## Parallel foundation package cut over

A parallel "clean-backend" foundation package was bootstrapped on **2026-07-11** (commit `4bfb61b28`, "Add parallel clean-backend K-001 bootstrap package") as an alternative structure. On **2026-07-13** the codebase cut over to the RLM-native backend (commit `a36b25605`, "Cut over to the RLM-native backend"), and the parallel foundation package was dropped.

**Replacement.** `src/fleet_rlm/` is the canonical RLM-native backend. There is no compatibility runtime and no dual-serve path.

## Native DSPy migration 3.2.x to 3.3.0

DSPy moved from 3.2.x to the 3.3.0 native contract during July and August 2026. Construction and caller-owned interpreter invocation were adapted to DSPy's final contract, and Fleet stopped projecting a second token-level streaming protocol. The adoption commit is `0aa573419` on **2026-08-05**, "feat(rlm): adopt DSPy 3.3.0 native contract (#404)", with follow-up hardening on 2026-08-07/08. DSPy is pinned to `>=3.3.0,<3.4` in `pyproject.toml`, and `src/fleet_rlm/rlm/dspy_contract.py` asserts the 3.3.x line.

**Replacement.** One fresh native `dspy.RLM` per Turn with an immutable `REPLHistory` per invocation and `Prediction.trajectory` as the observation source. See [DSPy contract](systems--rlm-runtime--dspy-contract).

## Daytona SDK-direct consolidation

Daytona access was consolidated to run direct against the SDK. The count of Daytona files appears to have dropped from about 26 to roughly 19 during this phase (the current `src/fleet_rlm/daytona/` holds 20 `.py` files). A consolidation marker is commit `59c3f4595` on **2026-07-25**, "refactor(daytona): consolidate orphan modules and extract volume types to files/". FastAPI was also pinned up through 0.141.1 (commit `c855a882f`, **2026-07-31**).

**Replacement.** `src/fleet_rlm/daytona/` is the exclusive SDK boundary, enforced by `scripts/check_codebase_tree.py`.

## Canonical Alembic baseline

Schema management moved onto one canonical Alembic baseline. The baseline arrived with the coordinated Turn state on **2026-07-13** (commit `31d9ac306`, "feat(persistence): add coordinated Turn state and canonical baseline"). The baseline is the first of three migrations:

- `019f5b3c96bd` canonical coordinated Turn baseline
- `019f7950a1b2` Turn settling recovery
- `019f8c1d2e3f` Run recovery scan index

**Replacement.** Alembic owns the live schema; `create_tables` is restricted to explicit SQLite test/offline helpers, and `ensure_database_compatible` fails closed if the database is not at the canonical head. See [Persistence](systems--persistence).

## Legacy root `MEMORIES.md` migrated

The legacy root `MEMORIES.md` was migrated to `memory/MEMORIES.md` on first open, never losing content. Workspace Memory is now distinct workspace-wide immediate state at the `memory/MEMORIES.md` path under the mounted workspace Volume subpath. The full lifecycle work (with per-Turn digest injection) is commit `0b5f197a5` on **2026-08-09**.

**Replacement.** `src/fleet_rlm/daytona/workspace_memory.py` and the `memory/` helpers under `src/fleet_rlm/files/`. See [Workspace memory](features--workspace-memory).

## WS-7 deviation ended the no-delete invariant

The former append/update-only "no delete Tool" invariant was ended by the user-approved WS-7 deviation. Full read/write/edit/delete CRUD on workspace and project roots landed on **2026-08-09** (commit `95691f239`), with the capability documented the same day (`64f6b925a`). Delete and edit target regular files only, delete also removes EMPTY directories, and it never recurses or follows symlinks; optional `expected_sha256` preconditions guard mutations. `src/fleet_rlm/daytona/workspace_agent.py` owns the mutation semantics.

**Replacement.** Strict file-and-empty-directory delete/edit tools (`delete_workspace_path`, `edit_workspace_text`, `delete_project_path`, `edit_project_text`). See [Files and workspace](systems--files-workspace).

## Key source files

| File | Migration role |
| --- | --- |
| `tools/fleet-tui/` | Replacement for the removed web frontend and classic renderer |
| `src/fleet_rlm/api/sse.py` | Replacement transport for `/api/v1`, WebSocket, and legacy chat |
| `src/fleet_rlm/api/local_scope.py` | Replacement for hosted `AUTH_MODE=neon` auth |
| `src/fleet_rlm/rlm/dspy_contract.py` | The DSPy 3.3.x native contract |
| `src/fleet_rlm/persistence/database.py` | Alembic compatibility for the canonical baseline |
| `src/fleet_rlm/daytona/workspace_memory.py` | Migrated `MEMORIES.md` and the WS-7 memory lifecycle |
| `src/fleet_rlm/daytona/workspace_agent.py` | WS-7 delete/edit mutation semantics |
