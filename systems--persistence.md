# Persistence
Active contributors: Zachary BENSALEM


The persistence layer stores Sessions, Turns, Runs, Sandbox bindings, Attachments, Artifacts, and Skills in a SQLAlchemy async database. Live schema evolution is owned by Alembic through one canonical baseline; the in-memory and SQL run state stores share one pure claim-transition policy so behavior stays identical across test and production.

## Purpose

Persistence gives the RLM backend a durable record of every Turn and its ownership lifecycle. It is the contract between a live `dspy.RLM` execution and the replayable, committed history the pi-tui client reloads. The design keeps two concerns apart: the domain lifecycle code in `src/fleet_rlm/chat/` decides what a Run should do, and the persistence repositories apply those decisions inside the locks, `AsyncSession`s, and transactions that only facades own. SQLite is the offline/test database, PostgreSQL is the live target, and `src/fleet_rlm/persistence/database.py` normalizes both URLs onto their async drivers.

## Directory layout

```
src/fleet_rlm/persistence/
├── __init__.py
├── database.py          # async engine, URL normalization, compatibility checks, SQLite create_tables
├── models.py            # SQLAlchemy ORM rows (User, Workspace, Session, Turn, Run, SandboxBinding, Attachment, Artifact, Skill)
└── repositories/
    ├── __init__.py      # re-exports concrete adapters
    ├── artifacts.py     # SqlAlchemyArtifactCatalog
    ├── attachments.py   # SqlAlchemyAttachmentCatalog
    ├── run_claim_decisions.py  # pure idempotency / active-Run fencing decisions
    ├── run_codec.py     # ORM <-> domain and durable JSON conversion
    ├── run_final_state.py      # commit / settlement transitions
    ├── run_liveness.py         # heartbeat, recovery ownership, cancellation, tombstones
    ├── run_queries.py          # replay / history projections
    ├── sandbox_bindings.py     # SqlAlchemySandboxBindingStore
    ├── session_catalog.py      # SqlAlchemySessionCatalog, InMemorySessionCatalog
    └── turns.py                # InMemoryRunStateStore, SqlAlchemyRunStateStore
migrations/
├── versions/
│   ├── 019f5b3c96bd_canonical_coordinated_turn_baseline.py
│   ├── 019f7950a1b2_add_turn_settling_recovery.py
│   └── 019f8c1d2e3f_add_run_recovery_scan_index.py
alembic.ini
```

## Key abstractions

| Type | File | Description |
| --- | --- | --- |
| ORM base | `src/fleet_rlm/persistence/models.py` | Declarative `Base` and all table rows, portable UUID keys and JSON columns. |
| Engine helper | `src/fleet_rlm/persistence/database.py` | `create_async_engine_from_url`, `create_session_factory`, `check_database_compatibility`, `ensure_database_compatible`. |
| Run codec | `src/fleet_rlm/persistence/repositories/run_codec.py` | Central conversion between `ClaimState`/`CommittedTurn` domain values and SQL rows or JSON. |
| Claim decisions | `src/fleet_rlm/persistence/repositories/run_claim_decisions.py` | Pure replay, active-Run conflict, and fresh-claim construction rules. |
| Liveness | `src/fleet_rlm/persistence/repositories/run_liveness.py` | Heartbeat, recovery ownership, fencing, cancellation marking, tombstone persistence. |
| Final state | `src/fleet_rlm/persistence/repositories/run_final_state.py` | Commit and settlement transitions for both stores. |
| Query projections | `src/fleet_rlm/persistence/repositories/run_queries.py` | Durable replay and Session-history reads. |
| In-memory store | `src/fleet_rlm/persistence/repositories/turns.py` | `InMemoryRunStateStore` sharing the same atomic claim contract as SQL. |
| SQL store | `src/fleet_rlm/persistence/repositories/turns.py` | `SqlAlchemyRunStateStore` owning the `AsyncSession` and transactions. |
| Session catalog | `src/fleet_rlm/persistence/repositories/session_catalog.py` | SQL read-oriented Session and Turn page projection. |

## How it works

```mermaid
flowchart TD
    LIFE[chat/run_lifecycle.py RunLifecycleService] -->|ClaimCommand| FACADE[InMemoryRunStateStore / SqlAlchemyRunStateStore]
    FACADE -->|pure decisions| DEC[run_claim_decisions.py]
    FACADE -->|conversion| CODEC[run_codec.py]
    FACADE -->|final transitions| FINAL[run_final_state.py]
    FACADE -->|liveness| LIVE[run_liveness.py]
    FACADE -->|replay/history| QUERY[run_queries.py]
    CODEC -->|TurnRow / ArtifactRow / RunRow| DB[(SQLAlchemy async DB)]
    DB -->|Alembic head| AL[alembic.ini + migrations/versions]
```

The two state stores expose the same `transition_claim()` operation. They route each `ClaimCommand` through the pure decision helpers in `run_claim_decisions.py`, translate domain values with `run_codec.py`, apply liveness in `run_liveness.py`, and settle final states in `run_final_state.py`. `run_codec.py` is the single place ORM rows become domain values and durable JSON. `run_liveness.py` implements startup recovery: it loads bounded nonterminal `running`/`settling` rows, takes conditional recovery ownership, and either completes the stale-claim transition or restores the original owner with retry metadata when a provider fence fails.

`CommittedTurn` is the only replay source. On a successful commit, the SQL store writes one `user` and one `assistant` `TurnRow` (plus `ArtifactRow`s) and advances the Session `checkpoint_version` inside one transaction, gated by `_validate_sql_claim` in `src/fleet_rlm/persistence/repositories/run_claim_decisions.py` to reject stale or foreign claims. Cancellations persist a bounded tombstone through `_cancel_tombstone_rows`.

## Integration points

- Alembic owns the live schema. `src/fleet_rlm/persistence/database.py` never applies migrations at startup; `ensure_database_compatible` fails closed if the database is not at the canonical Alembic head, and the remediation is `uv run python scripts/db_init.py`. Run `uv run alembic upgrade head` and `uv run alembic check` to evolve and verify.
- `create_tables` in `src/fleet_rlm/persistence/database.py` is restricted to explicit SQLite test/offline helpers and is never called by live startup.
- Composition wires the stores: the Daytona composition builds `SqlAlchemyRunStateStore`, `SqlAlchemySessionCatalog`, `SqlAlchemySandboxBindingStore`, and the artifact/attachment catalogs in `src/fleet_rlm/composition/daytona.py`. The local composition in `src/fleet_rlm/composition/common.py` picks the in-memory store when no session factory exists.
- Startup recovery calls `reconcile_settling` on the run-state store with a bounded fence, owned by the composition layer.

## Entry points for modification

- Change the schema by writing a new Alembic revision under `migrations/versions/`, then run `uv run alembic upgrade head` and `uv run alembic check`.
- Add a domain state transition by editing the pure policy in `src/fleet_rlm/persistence/repositories/run_claim_decisions.py` and the corresponding encoding in `src/fleet_rlm/persistence/repositories/run_codec.py`.
- Add a read or replay projection in `src/fleet_rlm/persistence/repositories/run_queries.py`.
- Change the pool, timeout, or compatibility behavior in `src/fleet_rlm/persistence/database.py`.

## Key source files

| File | Role |
| --- | --- |
| `src/fleet_rlm/persistence/models.py` | All SQLAlchemy table rows and constraints. |
| `src/fleet_rlm/persistence/database.py` | Async engine, URL normalization, compatibility check, SQLite test helper. |
| `src/fleet_rlm/persistence/repositories/turns.py` | In-memory and SQL run state store facades. |
| `src/fleet_rlm/persistence/repositories/run_codec.py` | ORM/domain and durable JSON conversion. |
| `src/fleet_rlm/persistence/repositories/run_claim_decisions.py` | Idempotency and active-Run fencing. |
| `src/fleet_rlm/persistence/repositories/run_liveness.py` | Heartbeat, recovery, cancellation, tombstones. |
| `src/fleet_rlm/persistence/repositories/run_final_state.py` | Commit and settlement transitions. |
| `migrations/versions/019f5b3c96bd_canonical_coordinated_turn_baseline.py` | Canonical baseline for the live schema. |
| `alembic.ini` | Alembic configuration pointing at `migrations`. |

See the [Turn pipeline](turn-pipeline/index.md) for how persistence is driven at runtime, and [Configuration](systems--configuration) for how the database URL is selected per profile.
