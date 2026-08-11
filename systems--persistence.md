# Persistence and schema
Active contributors: Zachary BENSALEM

Fleet persistence is the durable half of the Turn contract. SQL stores
ownership, Session metadata, Run claims, committed Turns, and Artifact metadata;
the Workspace Volume stores bytes such as Attachments, Artifacts, Session
Workspace files, and Memory. A SQL row is never treated as a substitute for
the Volume object it references.

## Boundary and commit path

```mermaid
sequenceDiagram
    participant C as TurnCoordinator
    participant R as RunStateStore facade
    participant V as Workspace Volume
    participant DB as SQL transaction
    C->>R: begin(idempotency key, fingerprint)
    R-->>C: replay or claimed Run
    C->>V: stage candidate bytes
    C->>R: commit(CommittedTurn, promoted artifacts)
    R->>DB: lock Run + Session
    R->>DB: insert user/assistant Turns and Artifact rows
    R->>DB: advance checkpoint and release claim
    DB-->>R: committed receipt
    R-->>C: durable replay receipt
```

`RunLifecycle.finish()` owns the successful commit boundary: it validates the
result, promotes Artifact Candidates, optionally writes the private
commit-gated `result.json` derivative, and commits the Turn. The
`TurnCoordinator` owns stream settlement and cleanup, not database row
construction. A failed commit must not publish a Turn or Artifact identity.

## Canonical SQL tables

The ORM in
`src/fleet_rlm/persistence/models.py`
defines the current model. UUID primary keys and portable JSON columns keep the
schema usable with SQLite test databases and PostgreSQL deployment databases.

| Table | Durable responsibility | Important invariants |
| --- | --- | --- |
| `fleet_users` | Local or future external user scope | `external_subject` is optional and unique |
| `fleet_workspaces` | Workspace ownership and creation metadata | Parent of Sessions, Attachments, Artifacts, and retained Skills |
| `fleet_sessions` | Session title/status and checkpoint | User/Workspace foreign keys; `(workspace_id, updated_at)` index |
| `fleet_turns` | Ordered user and assistant replay records | Unique `(session_id, sequence)` and `(run_id, role)`; role-shaped JSON check |
| `fleet_runs` | Idempotency, claim ownership, liveness, outcome, recovery | Status/claim shape checks; one live idempotency key and one active Run per Session |
| `fleet_sandbox_bindings` | Session-to-Sandbox/Volume binding metadata | One row per Session; unique `session_id` |
| `fleet_attachments` | Authorized uploaded-byte metadata | Non-negative size and 64-character SHA-256 checks |
| `fleet_artifacts` | Committed Artifact metadata | Written in successful Turn commit; size and checksum checks |
| `fleet_skills` | Retained metadata for older/custom records | Active bundled catalog is in memory, not this table |

`fleet_runs.status` is one of `running`, `settling`, `completed`, `failed`,
`cancelled`, or `timeout`. A running or settling row retains `claim_owner` and
`claim_heartbeat_at`. A completed row has a commit checkpoint and no live
claim. Terminal failure rows retain a bounded failure code/message and release
the claim. A cancellation can also create a durable bounded tombstone in
`fleet_turns`, so history records that an attempt occurred.

## Repository facades

Repositories own `AsyncSession` scope, locks, transactions, and mapping between
ORM rows and domain values. Internal helpers in
`src/fleet_rlm/persistence/repositories/`
do not open independent sessions or commit behind the facade.

| Facade | Contract |
| --- | --- |
| `SqlAlchemySessionCatalog` | Creates, lists, updates, archives, and paginates owned Sessions and ordered Turn history |
| `SqlAlchemyRunStateStore` | Begins/replays idempotent Runs, commits Turns, transitions claims, requests cancellation, and reconciles stale settling work |
| `SqlAlchemyAttachmentCatalog` | Owns Attachment metadata and access checks; byte storage stays behind a blob gateway |
| `SqlAlchemyArtifactCatalog` | Reads committed Artifact metadata and enumerates storage references/completed or active Runs for cleanup |
| `SqlAlchemySandboxBindingStore` | Gets/upserts validated per-Session Sandbox/Volume bindings, retrying a first-write race |
| `InMemoryRunStateStore` | Lock-backed deterministic parity adapter for private tests |
| `InMemorySessionCatalog` | Deterministic Session/history adapter registered with the private composition |

Run claim decisions are shared between the SQL and in-memory adapters. The
pure policy in `run_claim_decisions.py` checks idempotency fingerprints, rejects
an active Session conflict, validates the claim owner and checkpoint, and
constructs new claim tokens. `run_final_state.py` applies the same transition
shapes to either storage implementation.

## Claims, replay, and recovery

1. `begin()` locks the owned Session, checks the `(session_id,
   idempotency_key)` live index, and compares the request fingerprint.
2. A matching completed Run returns its committed receipt; a matching active
   Run returns an in-progress error; a different fingerprint returns an
   idempotency conflict.
3. A fresh Run snapshots `base_checkpoint_version`, records a heartbeat-backed
   claim, and reads committed Session history.
4. `commit()` locks the Run and Session, fences stale owners and checkpoint
   versions, inserts the user/assistant pair and promoted Artifact rows, then
   advances the Session checkpoint in the same transaction.
5. Cancellation and failures use the claim transition state machine. Settling
   state allows cleanup/recovery to finish without publishing a successful
   Turn.
6. Startup recovery loads bounded `running`/`settling` candidates ordered by
   heartbeat, conditionally claims a recovery owner, fences provider Session
   state, and either finalizes stale failure/cancellation or restores ownership
   for a later retry.

The recovery scan is bounded to 100 rows per batch and runs under the startup
recovery deadline. Provider fence failures are counted and logged without
exposing provider exception text.

## Alembic ownership

`migrations/versions/019f5b3c96bd_canonical_coordinated_turn_baseline.py`
creates the canonical tables. The later revisions add `settling`,
`terminal_intent`, recovery metadata, and the `(status, claim_heartbeat_at)`
recovery index. Live startup verifies that `alembic_version` matches the
current head and fails closed; it does not run migrations.

`create_tables()` in
`src/fleet_rlm/persistence/database.py`
is explicitly limited to private SQLite/offline tests. For a real database:

```bash
uv run python scripts/db_init.py
uv run alembic check
```

The database helper normalizes `postgres://` and synchronous-looking SQLite
URLs to async drivers. PostgreSQL engines use pre-ping, a 30-minute recycle,
and a bounded 30-second connect timeout for scale-to-zero Lakebase behavior.

## Source map

| Concern | Full path |
| --- | --- |
| ORM tables | `src/fleet_rlm/persistence/models.py` |
| Engine, URL normalization, compatibility | `src/fleet_rlm/persistence/database.py` |
| Session and history facade | `src/fleet_rlm/persistence/repositories/session_catalog.py` |
| Run facade | `src/fleet_rlm/persistence/repositories/turns.py` |
| Claim decisions and liveness | `src/fleet_rlm/persistence/repositories/run_claim_decisions.py` and `src/fleet_rlm/persistence/repositories/run_liveness.py` |
| Commit transitions and codecs | `src/fleet_rlm/persistence/repositories/run_final_state.py` and `src/fleet_rlm/persistence/repositories/run_codec.py` |
| Migrations | `migrations/versions/` |

See [Sessions and history](systems--sessions-history), [Turn lifecycle and
commit](turn-pipeline/lifecycle-and-commit.md), and
[Artifacts](systems--artifacts).
