# Memory candidates
Active contributors: Zachary BENSALEM


Memory candidates are the autonomous-learning path into Workspace memory. Where `remember` writes a record immediately, `propose_memory` records an immutable, bounded proposal in host Run state that is only promoted into durable memory after a successful Turn commit. The seam keeps learning off the Turn critical path and gives settlement an explicit, reversible promotion step.

## Purpose

A user asking the model to remember something calls `remember`, which appends immediately. An agent learning something on its own is a different case: it may be speculative, so Fleet does not write it straight to the durable log. The Root RLM instead calls `propose_memory`, which records the candidate with no Volume, database, or Workspace-memory write. Only after the assistant Turn commits durably does lifecycle settlement best-effort-promote valid candidates as `agent_candidate` v3 rows.

Autonomous proposals are off by default. Policy controls which canonical categories the Root may use through `[defaults.rlm] autonomous_memory_categories`; an empty list disables the tool.

## How it works

A proposal produces one immutable `MemoryCandidate` owned by exactly one live Run. The collector enforces bounds: at most 16 candidates, at most 16 KiB total, one learning capped to leave room for the v3 record envelope, and an optional `supersedes_id` that targets an existing durable eight-hex Workspace memory row. Candidate ids are twelve-hex acknowledgment references, not durable memory ids.

```mermaid
flowchart TD
    ROOT[dspy.RLM Root] -->|propose_memory| COLL[MemoryCandidateCollector<br/>run-scoped, bounded]
    COLL -->|candidate in host state| RUN[Run state]
    ROOT -->|SUBMIT / finish| TURN[Turn lifecycle]
    TURN -->|atomic durable assistant-Turn commit| COMMIT{Commit ok?}
    COMMIT -->|no| DISCARD[discard proposals]
    COMMIT -->|yes| SETTLE[post-commit settlement]
    SETTLE --> PROMOTE[promote_memory_candidates]
    PROMOTE -->|valid, deduped, supersession honored| MEM[(memory/MEMORIES.md<br/>agent_candidate rows)]
    PROMOTE -->|conflict or failure| WARN[bounded warning; never rolls back Turn]
```

Gating and discard rules:

- **Policy gates at proposal and at promotion.** The collector is constructed with the allowlisted categories and refuses proposals outside them. Promotion re-checks category and content, exact-dedupes against the active-memory view, and honors active supersession.
- **Recursive children cannot call it.** `propose_memory` is Root-only; a child RLM never sees the tool.
- **Failed Runs discard.** Failed, cancelled, timed-out, or settlement-failed Runs drop their proposals outright.
- **Promotion is best-effort and non-blocking on commit.** It runs as owned work through `OwnedPostCommitMemoryPromotion` with a bounded post-commit deadline. A failed promotion records a bounded warning and never rolls back the committed Turn.
- **Replay never re-runs proposal or promotion.** Proposals live in Run state and are not replayed from committed history.

Promotion outcomes are summarized by `MemoryCandidatePromotionResult` (proposed, promoted, duplicate, dropped, failure counts, bytes, and bounded reasons). `WorkspaceMemoryConflictError` (such as `memory_id_collision` or `supersedes_not_active`) is handled as a drop rather than a failure.

## Integration points

- The optional Root-only tool is bound by `MemoryCandidateToolHost.as_tools()` in `src/fleet_rlm/files/memory_candidate_tools.py`.
- Policy drives availability: `autonomous_memory_categories` from the selected TOML profile reaches the collector through the execution spec and is editable in the loopback settings API.
- The promotion seam runs in lifecycle settlement after a durable assistant-Turn commit (`src/fleet_rlm/chat/post_commit_memory.py`), and the owned wait keeps started promotion work settled before Run resources release.
- Promotion writes through the same `WorkspaceMemoryStore` used by `remember`, so the resulting rows are ordinary active-memory records with `source: agent_candidate`. See [Workspace memory](features--workspace-memory).

## Entry points for modification

- Change proposal bounds, normalization, or the collector in `src/fleet_rlm/files/memory_candidates.py`.
- Change the `propose_memory` Tool description or event view in `src/fleet_rlm/files/memory_candidate_tools.py`.
- Change when and how promotion is owned and waited on in `src/fleet_rlm/chat/post_commit_memory.py`.
- Change promotion policy or dedupe behavior in `src/fleet_rlm/files/memory_candidates.py`.

## Key source files

| File | Role |
| --- | --- |
| `src/fleet_rlm/files/memory_candidates.py` | Candidate model, collector, normalization, and `promote_memory_candidates`. |
| `src/fleet_rlm/files/memory_candidate_tools.py` | Root-only `propose_memory` DSPy Tool and event view. |
| `src/fleet_rlm/chat/post_commit_memory.py` | Owned post-commit promotion with a bounded deadline. |
| `src/fleet_rlm/files/memory_models.py` | Shared record formats and the durable store port. |

Related: [Workspace memory](features--workspace-memory), [Turn execution](features--turn-execution), [Idempotency and cancellation](features--idempotency-cancellation), and the [Workspace memory system](systems--workspace-memory).
