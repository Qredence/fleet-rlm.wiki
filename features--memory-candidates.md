# Memory candidates
Active contributors: Zachary BENSALEM

Memory Candidates are optional Root-only proposals for durable cross-Session
learning. They are not Workspace Memory writes. A proposal is host state owned
by one Run and is promoted only after the Turn has already committed.

## Propose

When policy enables an allowlist of autonomous categories, the Run receives:

```text
propose_memory(
  key_learning="The project uses compact Markdown reports.",
  category="Project",
  supersedes_id=null
)
```

The Tool is intentionally narrow. It rejects disallowed categories, invalid
IDs, empty or oversized learnings, and policy-unsafe content. It deduplicates
an identical pending proposal, assigns a 12-hex candidate acknowledgment ID,
and never touches `memory/MEMORIES.md`. The candidate may optionally name an
active eight-hex Memory ID to supersede later.

Bounds are per Run: at most 16 candidates, at most 16 allowed categories, at
most 16,384 candidate-learning bytes total, and a per-record learning budget
reserved for the v3 envelope. Candidate IDs are references only; they are not
durable Memory IDs.

## Post-commit promotion

After `RunLifecycle.finish()` commits the Turn, the Daytona environment drains
the candidate collector and runs best-effort promotion:

1. normalize the policy category allowlist and every candidate;
2. take one bounded active-memory snapshot;
3. drop denied or malformed candidates;
4. deduplicate exact active `(category, learning)` content;
5. require a named `supersedes_id` to be active at promotion time;
6. create a fresh v3 `agent_candidate` record with a new eight-hex Memory ID;
7. append through the mounted store, preserving its lock and conflict gate; and
8. continue after per-candidate conflicts where possible.

The outcome reports only proposed, promoted, duplicate, dropped, failed, byte,
and bounded reason counts. A store-full, race, or provider failure never rolls
back the already committed Turn. A failed promotion is logged and remains
fail-soft.

```mermaid
sequenceDiagram
    participant R as Run collector
    participant C as Turn Commit
    participant M as Memory store
    R->>R: validate + hold proposal
    R->>C: commit successful Turn
    C->>M: snapshot active IDs
    C->>M: append agent_candidate v3 row
    M-->>C: promote / duplicate / drop / fail
```

## When to use it

Use Candidates only for stable, non-secret evidence likely to help future
workflows: a project convention, a durable preference, or a repeatable
workflow. Use explicit `remember` when the user asked for persistence. Use
Session Workspace for temporary state and Artifacts for generated output.
Never propose credentials, raw source documents, transient task details, or
ordinary conversational facts.

## Source map

| Responsibility | Source |
| --- | --- |
| Candidate collector and promotion policy | `src/fleet_rlm/files/memory_candidates.py` |
| `propose_memory` Tool | `src/fleet_rlm/files/memory_candidate_tools.py` |
| Run wiring and post-commit call | `src/fleet_rlm/daytona/run_environment.py` and `src/fleet_rlm/chat/run_lifecycle.py` |
| Durable Memory record contract | `src/fleet_rlm/files/memory_models.py` |
| Candidate tests | `tests/unit/backend/files/test_memory_candidates.py` and `tests/unit/backend/daytona/test_memory_candidate_promotion_flow.py` |

See [Workspace Memory](features--workspace-memory), [Memory system](systems--workspace-memory),
and [Turn lifecycle](systems--turn-pipeline--lifecycle-and-commit).
