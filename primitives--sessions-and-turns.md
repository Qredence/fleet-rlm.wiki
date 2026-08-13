# Sessions and turns
Active contributors: Zachary BENSALEM


Sessions and Turns are the conversation primitives. A Session is a container that owns an ordered list of committed Turn history. A Turn is one user request executed by a fresh `dspy.RLM`; when it succeeds it commits a `CommittedTurn`, the only replay source for that Session's history.

## Purpose

The Session groups Turns under a single local BYOK User and Workspace scope, and the Turn is the unit of execution and durability. A Turn request arrives at `POST /api/sessions/{session_id}/turns` with a required `Idempotency-Key`, opens a claim, runs an RLM, and atomically commits either a successful `CommittedTurn` or a cancellation tombstone. No Turn content becomes durable history until that commit succeeds. The primitives page for [Runs and Claims](primitives--runs-and-claims) covers the execution record behind each Turn; this page focuses on the conversation object model.

## Object model

`src/fleet_rlm/sessions/models.py` defines the domain values:

- **TurnAccess**: authenticated `user_id` and `workspace_id` authority for one Turn.
- **TurnInput**: version-2 user input with `text` (max 100,000 chars), up to 32 `attachment_ids`, and up to 4 `skill_selections`. It exposes `canonical_json` and a SHA-256 `fingerprint` used for idempotent claim binding, plus `acceptable_fingerprints` that accept legacy v1 baselines with no Skill selections.
- **HistoryMessage** and **SessionHistory**: role-tagged `user`/`assistant` messages projected for the host `read_session_history` Tool.
- **UserTurnRecord** and **AssistantTurnRecord**: typed ordered turn rows with a `sequence` and `run_id`.
- **SessionRecord**: the container row with `id`, scope, `status`, `title`, and a `checkpoint_version` that increments on each commit.

`src/fleet_rlm/sessions/committed_turn.py` defines the durable aggregate:

- **CommittedTurn**: `schema_version` 1, an ordered tuple of `parts`, and an optional `trace_id`. Invariants: exactly one `UsagePart`, at most one `StructuredResultPart`, exactly one final non-blank `TextPart`, and parts in canonical band order (execution, artifact, usage, structured result, text).
- **CommittedPart**: the closed union of part types: `StepPart`, `ReasoningPart`, `CodePart`, `OutputPart`, `ToolCallPart`, `SkillPart`, `AttachmentPart`, `WarningPart`, `StatusPart`, `ArtifactPart`, `UsagePart`, `StructuredResultPart`, and `TextPart`.
- **CommittedTurnCodec**: a strict JSON codec for the versioned envelope.

`src/fleet_rlm/sessions/assistant_parts.py` holds the canonical Pydantic discriminated union (`AssistantPart`, `Field(discriminator="type")`) that validates wire-shape durable content. It converts between `CommittedPart` dataclasses and `*AssistantPart` Pydantic models so reload projection and persistence share one vocabulary, separate from live SSE transport chunks.

## Where it appears

| System | Appearance |
| --- | --- |
| HTTP routes | `POST /api/sessions/{session_id}/turns` (`src/fleet_rlm/api/routes/turns.py`), Session list/get/archive in `src/fleet_rlm/api/routes/sessions.py`. |
| Turn coordination | `TurnCoordinator.open()` in `src/fleet_rlm/chat/turn_coordinator.py` binds input to a Run claim. |
| History tool | `read_session_history` host Tool in `src/fleet_rlm/sessions/history_tools.py`, with a fixed 256 KiB aggregate byte budget. |
| Catalog | Session list/turn pagination protocol in `src/fleet_rlm/sessions/catalog.py`. |
| Persistence | Session and Turn rows written through `src/fleet_rlm/persistence/repositories/run_codec.py` and `turns.py`. |
| TUI | Reload projection in `tools/fleet-tui/src/tui/durable-projection.ts`. |

## How it flows

```mermaid
sequenceDiagram
    participant C as Client
    participant R as Turns route
    participant T as TurnCoordinator
    participant P as Persistence

    C->>R: POST /api/sessions/{id}/turns + Idempotency-Key
    R->>T: open(TurnAccess, TurnInput, idempotency_key)
    T->>P: atomic Run claim (replay or fresh)
    T-->>R: stream RuntimeEvents over SSE
    T->>P: RunLifecycle.finish() commit
    P-->>T: CommittedTurn + Artifact rows
    T-->>C: artifact.created*, then run.completed
```

A successful commit writes a user `TurnRow` and an assistant `TurnRow` (the `run_id`) plus any `ArtifactRow`s inside one transaction and increments the Session `checkpoint_version`. A failed commit advances no Session history. Cancellation writes a `StatusPart` tombstone instead.

## Key source files

| File | Role |
| --- | --- |
| `src/fleet_rlm/sessions/models.py` | Session, Turn input, history domain values. |
| `src/fleet_rlm/sessions/committed_turn.py` | The durable committed Turn aggregate and codec. |
| `src/fleet_rlm/sessions/assistant_parts.py` | Canonical Pydantic part vocabulary. |
| `src/fleet_rlm/sessions/history_tools.py` | Host `read_session_history` Tool with byte budget. |
| `src/fleet_rlm/sessions/catalog.py` | Session catalog protocol and sequence cursor. |
| `src/fleet_rlm/api/routes/turns.py` | Turn creation endpoint and SSE stream. |
| `src/fleet_rlm/persistence/repositories/run_codec.py` | ORM/JSON conversion for committed Turns. |

See also [Turn pipeline](systems--turn-pipeline) and [Sessions and history](systems--sessions-history) for implementation depth.
