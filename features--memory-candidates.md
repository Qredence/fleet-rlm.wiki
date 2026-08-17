# Memory candidates
Active contributors: Zachary BENSALEM

## Purpose

Memory candidates are the opt-in path for autonomous learning: letting the agent record durable
Workspace Memory on its own, rather than only when the user explicitly says "remember this".
Because an agent writing to its own long-term memory is risky, the whole pipeline is policy-gated,
commit-gated, and crash-recoverable. The user-facing `remember` flow is unchanged and lives in
[Workspace memory](features--workspace-memory); this page covers the `propose_memory` path and the P23
promotion outbox.

## How it works

### Policy gate and proposals

Autonomous learning defaults to off: `rlm.autonomous_memory_categories` in `config/fleet.toml`
defaults to `[]` (validated in `src/fleet_rlm/config.py`, editable via the loopback settings API).
Only when the selected profile lists one or more canonical categories does Turn preparation build
a `MemoryCandidateCollector` and bind `propose_memory` (via `MemoryCandidateToolHost` in
`src/fleet_rlm/files/memory_candidate_tools.py`) onto the Root RLM. When the list is empty, the
tool and its event view are absent entirely. Recursive child RLMs never see it; it is Root-only.

A proposal writes nothing durable. `MemoryCandidateCollector.propose()` in
`src/fleet_rlm/files/memory_candidates.py` validates the category against the allowlist,
normalizes the learning, enforces bounds (16 candidates per Run, 16 KiB aggregate, per-learning
cap of the 4 KiB record budget minus a 192-byte envelope), and appends an immutable
`MemoryCandidate` to Run state only. No Volume write, no database write, no memory mutation.
Candidate ids are 12-hex acknowledgment references, not durable memory ids; an optional
`supersedes_id` may name an existing 8-hex active memory but is revalidated only at promotion.
Identical repeated proposals collapse onto the pending candidate. Failed, cancelled, timed-out, or
settlement-failed Runs discard the collector without any memory effect.

### Commit-time intents and best-effort promotion

At successful Turn Commit, `build_memory_promotion_intents()` pins one `MemoryPromotionIntent` per
accepted candidate: the canonical v3 record text (`source:agent_candidate`) is minted once, with a
deterministic memory id, so that every later replay appends byte-identical text. Those intent rows
are inserted inside the commit transaction itself (`MemoryPromotionIntentRow` in the SQL store),
which is what makes the effect crash-recoverable instead of a hope. Right after commit,
`OwnedPostCommitMemoryPromotion` (wired in `src/fleet_rlm/daytona/run_environment.py`) runs the
fast path: `promote_memory_candidates()` rechecks everything before touching the store:
category still allowed by current policy, exact (category, learning) dedupe against one bounded
snapshot of active memory (up to 64 pages of 256), and supersession targets still active. The
mounted `memory_append` operation remains the authoritative gate for races. Promotion failure
never rolls back the committed Turn.

### P23 crash-recoverable outbox

The pre-P23 design stopped at that best-effort post-commit task: if the process died between
committing the Turn and finishing promotion, the candidates were gone. P23 adds two pieces.

`SqlAlchemyMemoryPromotionOutbox` in
`src/fleet_rlm/persistence/repositories/memory_promotion_intents.py` owns the durable rows with a
closed lifecycle: `pending -> completing -> completed` (or `failed` as a dead letter). Claims use
a compare-and-swap update (status + claim owner + heartbeat must match) so two reconcilers can
never deliver the same intent twice; a claim older than 60 seconds (`stale_claim_after_seconds`)
goes stale and `reclaim_stale()` requeues it. Retries back off exponentially from 30 s up to a
600 s cap, and after 5 attempts (`max_attempts`) a transient failure becomes a permanent
`failed` row with the closed reason recorded. Nothing is ever deleted; `summary()` gives bounded
status counts for diagnostics.

`MemoryOutboxReconciler` in `src/fleet_rlm/daytona/memory_outbox_reconcile.py` is the delivery
worker. Composition (`src/fleet_rlm/composition/daytona.py`) starts it as a deferred background
task (`run_deferred_memory_outbox_reconcile`, 60-second sweeps, never blocking startup readiness)
plus a startup stale-claim reclaim. Each sweep:

1. Claims a bounded batch of due intents (`FOR UPDATE` select + CAS update).
2. Groups by Workspace; intents whose category fell out of the current allowlist are completed as
   `policy_denied` without delivery.
3. Opens one ephemeral mounted Sandbox per Workspace and replays each intent's pinned
   `record_text` through `DaytonaWorkspaceMemoryStore.append_record`.
4. Maps the mounted agent's closed conflict vocabulary: exact-record replay returns the existing
   memory id (idempotent delivery, so the outbox is safe against double delivery);
   `supersedes_not_active` and `memory_id_collision` are terminal `completed` outcomes, never
   retried. Store-full/unavailable and unexpected errors requeue with the bounded retry policy;
   provider/gateway failure requeues the whole batch and flags `provider_unavailable` on the
   receipt. When the fast path fully succeeds, `complete_run()` bulk-completes the Run's intents;
   partial fast-path failures leave rows for the sweeper.

```mermaid
graph TD
  P[propose_memory during Run] --> C[MemoryCandidateCollector in Run state]
  C -->|successful Turn Commit| I[intent rows inserted in commit tx]
  I --> F[fast path: promote_memory_candidates]
  F -->|success| DONE[complete_run bulk-completes rows]
  F -->|crash or partial failure| O[rows stay pending]
  O --> R[MemoryOutboxReconciler 60 s sweeps]
  R -->|CAS claim + heartbeat| D[replay pinned v3 record via mounted agent]
  D -->|promoted / terminal drop| DONE
  D -->|transient failure| Q[requeue with backoff, dead-letter at 5 attempts]
```

## Integration points

- Tool telemetry stays minimal: `propose_memory` events project category, byte size, counts, and a
  `supersedes` boolean, never the learning text. Outbox receipts are counts and closed reason
  tokens only.
- The durable memory content stays Volume-owned; SQLite tracks recovery state, not memory records.
- Replay of a finished Turn does not re-run proposal or promotion.
- Category validation reuses the memory model layer (`normalize_workspace_memory_category` in
  `src/fleet_rlm/files/memory_models.py`), so candidate categories are exactly memory categories.

## Key source files

| File | Role |
|---|---|
| `src/fleet_rlm/files/memory_candidates.py` | Collector, promotion rechecks, intent pinning, outcome vocabulary |
| `src/fleet_rlm/files/memory_candidate_tools.py` | `propose_memory` tool host and event views |
| `src/fleet_rlm/persistence/repositories/memory_promotion_intents.py` | Outbox rows: CAS claim, complete, requeue, dead-letter, summary |
| `src/fleet_rlm/daytona/memory_outbox_reconcile.py` | Bounded reconciler replaying intents through ephemeral Sandboxes |
| `src/fleet_rlm/daytona/run_environment.py` | Fast-path wiring (`OwnedPostCommitMemoryPromotion`, intent builder) |

See [Workspace memory](features--workspace-memory) for the durable store these candidates promote into,
[Workspace memory system page](systems--workspace-memory) for store internals, and
[Persistence](systems--persistence) for the SQLAlchemy side of the outbox.
