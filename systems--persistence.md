# Persistence

Active contributors: Zachary BENSALEM

## Purpose

`src/fleet_rlm/persistence/` is Fleet's SQL layer: SQLAlchemy 2.x ORM models,
async engine/session helpers, and repository facades behind strict ownership
rules. Alembic owns the live schema (`migrations/`); `create_tables` exists
only for explicit SQLite test and offline helpers with a loud docstring warning.
In-memory and SQL Run stores share one pure claim-transition policy
(`decide_claim_transition` in `src/fleet_rlm/chat/run_claim.py`) through a
single `transition_claim()` facade seam, so the pure state machine stays
free of ORM code.

## Directory layout

```
src/fleet_rlm/persistence/
├── models.py                    # Base + all ORM rows (318 lines)
├── database.py                  # Engine/session helpers, Alembic head check
└── repositories/
    ├── __init__.py              # Public adapter exports
    ├── turns.py                 # InMemoryRunStateStore + SqlAlchemyRunStateStore
    ├── session_catalog.py       # InMemorySessionCatalog, SqlAlchemySessionCatalog
    ├── artifacts.py             # SqlAlchemyArtifactCatalog
    ├── attachments.py           # SqlAlchemyAttachmentCatalog
    ├── sandbox_bindings.py      # SqlAlchemySandboxBindingStore
    ├── run_codec.py             # Internal ORM/JSON codec helpers
    ├── run_claim_decisions.py   # Pure claim/idempotency decisions
    ├── run_liveness.py          # Fencing, heartbeat, cancel probes
    ├── run_final_state.py       # Commit/settlement transitions
    ├── run_queries.py           # Replay, receipt, history projections
    └── memory_promotion_intents.py  # P23 crash-recoverable outbox
```

## Key abstractions

| Type / function | File | Description |
|---|---|---|
| `Base` + row classes | `src/fleet_rlm/persistence/models.py` | `UserRow`, `WorkspaceRow`, `SessionRow`, `TurnRow`, `RunRow`, `SandboxBindingRow`, `AttachmentRow`, `ArtifactRow`, `SkillRow`, `MemoryPromotionIntentRow` |
| `create_async_engine_from_url()` | `src/fleet_rlm/persistence/database.py` | Normalizes `postgres://` → `postgresql+asyncpg`, `sqlite://` → `sqlite+aiosqlite`, strips unsupported `channel_binding`, applies Lakebase pool pre-ping/recycle and 30 s connect timeout |
| `ensure_database_compatible()` | `src/fleet_rlm/persistence/database.py` | Fails closed unless reachable and at the single Alembic head; remediation text is `uv run python scripts/db_init.py` |
| `create_tables()` | `src/fleet_rlm/persistence/database.py` | SQLite test/offline only; never called from live startup |
| `SqlAlchemyRunStateStore` | `src/fleet_rlm/persistence/repositories/turns.py` | Transaction-backed authoritative Turn lifecycle state |
| `InMemoryRunStateStore` | `src/fleet_rlm/persistence/repositories/turns.py` | Lock-backed parity adapter for the private test composition |
| `transition_claim()` | both stores in `turns.py` | One seam applying `ClaimCommand` values through pure policy |
| `ReconciliationSummary` | `src/fleet_rlm/persistence/repositories/turns.py` | Bounded startup-recovery accounting (candidates, recovered, fence failures, skipped, budget exhausted) |
| `SqlAlchemySessionCatalog` | `src/fleet_rlm/persistence/repositories/session_catalog.py` | Read-oriented session list/history over committed rows |
| `SqlAlchemyArtifactCatalog` / `SqlAlchemyAttachmentCatalog` | `repositories/artifacts.py`, `attachments.py` | Metadata catalogs; blob storage stays Volume/host-owned |
| `SqlAlchemySandboxBindingStore` | `repositories/sandbox_bindings.py` | Provider-neutral Sandbox session bindings |
| `SqlAlchemyMemoryPromotionOutbox` | `repositories/memory_promotion_intents.py` | CAS-fenced claim/complete/requeue for P23 Memory promotion intents |

## How it works

Schema invariants are enforced in DDL, not just Python:

- `fleet_runs` carries a status-shape `CheckConstraint`: `running` requires a
  claim owner and heartbeat; `settling` additionally requires a failure code
  and terminal intent; `completed` requires a commit checkpoint version and no
  claim; terminal `failed`/`cancelled`/`timeout` require a failure code and no
  claim. Two partial unique indexes per session guarantee one live Run and one
  live idempotency key.
- `fleet_turns` stores user and assistant rows with a role-shape check
  (`user_input_json` XOR `committed_turn_json`) and per-session sequence
  uniqueness. Assistant rows are written only inside the successful commit
  transaction.
- Every Attachment/Artifact row validates a 64-char checksum and non-negative
  byte size. `SkillRow` is retained history only: the active catalog is
  in-memory (see [Skills](systems--skills)).

State changes go through one policy seam. In-memory and SQL stores both
construct the pure claim state, call `decide_claim_transition(state, command)`
from `src/fleet_rlm/chat/run_claim.py`, and apply the returned transition via
internal helpers (`run_final_state._transition_sql_claim` /
`_transition_memory_claim`). Only the facades own locks, `AsyncSession`
handles, and transactions; `run_codec`, `run_claim_decisions`, `run_liveness`,
`run_final_state`, and `run_queries` are pure or session-injected helpers.

Startup recovery and fencing: when a live process restarts and finds rows in
`settling`, `reconcile_settling(fence, deadline=...)` claims each candidate
with a CAS recovery owner, fences the provider session (Daytona) through the
supplied callback, then completes or restores. In-memory stores always recover
settling runs as cancelled (in-memory workers cannot survive their process).

The P23 Memory promotion outbox (`MemoryPromotionIntentRow` +
`SqlAlchemyMemoryPromotionOutbox`) makes autonomous Memory candidate delivery
crash-recoverable. Rows are inserted only inside the successful Turn commit
transaction and pinned to canonical v3 record bytes, so replay at the mounted
Workspace Agent is byte-identical and idempotent. `claim_due` uses a
CAS-backed batch claim (status `pending` / stale `completing` → `completing`),
`complete` marks terminal delivery or drop, and `requeue` retries with
exponential backoff (base 30 s, cap 600 s, max 5 attempts) or dead-letters.
Delivery itself is Volume-owned; SQLite tracks recovery state only.

```mermaid
graph LR
  Coord[TurnCoordinator / lifecycle] -->|begin/commit/cancel| Store[SqlAlchemyRunStateStore]
  Store -->|pure policy| Policy[decide_claim_transition]
  Policy --> Store
  Store --> ORM[RunRow / TurnRow / ArtifactRow]
  Lifecycle[RunLifecycle.finish] -->|intents in commit txn| Outbox[MemoryPromotionIntentRow]
  Outbox -->|claim_due CAS| Reconciler[MemoryOutboxReconciler]
  Reconciler --> Complete[complete / requeue]
  Startup[Lifespan startup] --> Recover[reconcile_settling + fence]
  Recover --> Store
  Startup --> Reclaim[outbox reclaim_stale]
```

## Integration points

- [Composition](systems--composition) builds engines through `create_async_engine_from_url`,
  requires `ensure_database_compatible` before installing the inventory, and
  wires `SqlAlchemyRunStateStore` / `InMemoryRunStateStore` into
  `RunLifecycleService` and `TurnCoordinator`.
- [Turn pipeline](turn-pipeline/index.md) calls `begin`, `transition_claim`,
  `commit`, and `request_cancel` through `RunLifecycle`.
- [Composition](systems--composition) `install_daytona_composition` feeds the outbox
  into `RunLifecycleService(memory_outbox=...)` and starts the deferred
  `fleet-memory-outbox-reconcile` sweep plus the DB-only `reclaim_stale`
  startup step.
- Shutdown drains and disposes the engine through `RuntimeDatabaseLifecycle.aclose()`;
  Alembic migrations under `migrations/` are the only schema-evolution path
  (see [persistence docs](systems--persistence) ownership note and
  [reference/data-models](reference--data-models)).

## Entry points for modification

- Schema change: write an Alembic migration in `migrations/` first, then update
  `models.py`. Run `alembic check` against an upgraded empty database for
  drift; never edit `models.py` alone.
- New claim rule: change pure policy in `src/fleet_rlm/chat/run_claim.py`;
  the `transition_claim()` seam propagates it to both stores.
- Recovery behavior: `repositories/run_liveness.py` (fencing, recovery owner
  CAS) and `turns.py.reconcile_settling`.
- Outbox policy: `repositories/memory_promotion_intents.py` (backoff, caps);
  delivery logic lives in `src/fleet_rlm/daytona/memory_outbox_reconcile.py`
  (see [Daytona runtime](daytona-runtime/index.md)).
- Engine settings (pooling, timeouts): `database.py`.

## Key source files

| File | Role |
|---|---|
| `src/fleet_rlm/persistence/models.py` | Full SQLAlchemy schema and invariants |
| `src/fleet_rlm/persistence/database.py` | Async engine/session helpers and head-compat gate |
| `src/fleet_rlm/persistence/repositories/turns.py` | In-memory and SQL Run state facades |
| `src/fleet_rlm/persistence/repositories/memory_promotion_intents.py` | P23 outbox with CAS claim fencing |
| `src/fleet_rlm/persistence/repositories/run_final_state.py` | Commit/settlement transitions for both stores |
| `src/fleet_rlm/persistence/repositories/run_liveness.py` | Fencing, heartbeat, recovery ownership |
| `src/fleet_rlm/persistence/repositories/session_catalog.py` | Session read projections |
| `migrations/` | Alembic-owned live schema evolution |
