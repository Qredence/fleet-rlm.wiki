# Sessions and history

Sessions group ordered user and assistant Turns under one user and Workspace. This module defines the validated domain values, the sole replay serialization (`CommittedTurn`), the read catalog, and the bounded `read_session_history` Tool that exposes older committed messages to generated code.

## Purpose

- Validate and fingerprint Turn input for Session-scoped idempotency.
- Define the closed, canonical `CommittedTurn` aggregate that is the only replay source.
- Serve paged Session and Turn reads through the `SessionCatalog` protocol.
- Expose prior committed messages to the RLM through one byte-budgeted host Tool.

## Key abstractions

| Abstraction | Role | Source |
| --- | --- | --- |
| `TurnInput` / `TurnInputCodec` | Version-2 user input (text, up to 32 Attachment ids, up to 4 Skill selections) with canonical JSON, SHA-256 fingerprint, and v1 legacy replay tolerance | `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/sessions/models.py` |
| `TurnAccess` | Authenticated user and Workspace authority for one Turn | `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/sessions/models.py` |
| `SessionRecord`, `UserTurnRecord`, `AssistantTurnRecord` | Frozen durable records; the assistant record wraps a `CommittedTurn` | `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/sessions/models.py` |
| `HistoryMessage`, `SessionHistory` | The authorized canonical message view bound into the history Tool | `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/sessions/models.py` |
| `CommittedTurn` and `CommittedPart` variants | Closed part union: execution parts, `ArtifactPart`, `UsagePart`, `StructuredResultPart`, and one mandatory final `TextPart` | `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/sessions/committed_turn.py` |
| `CommittedTurnCodec` | Strict versioned JSON codec (schema version 1) with exact-field decode | `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/sessions/committed_turn.py` |
| `SessionCatalog` protocol | Create, list, get, update, archive Sessions and page Turns with a `SequenceCursor` (never an offset) | `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/sessions/catalog.py` |
| `SessionHistoryToolHost` | Binds one immutable `SessionHistory` into the `read_session_history` `dspy.Tool` | `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/sessions/history_tools.py` |

## How it works

A Turn begins by decoding and validating a `TurnInput` and computing its fingerprint, which binds the idempotency claim. On success, `TurnLifecycle.finish()` commits one `CommittedTurn`. The aggregate enforces canonical part ordering at construction: execution parts first (steps, reasoning, code, output, tool calls, skills, attachments, warnings), then artifacts, then exactly one usage part, at most one structured result, and exactly one final text part that must be last. `CommittedTurnCodec` revalidates every stored part on decode, rejecting unknown fields and malformed values.

History access is deliberately narrow. Fresh Turns receive only bounded `session_context` in their Signature inputs; older committed messages stay behind the Tool:

```mermaid
flowchart LR
    A[RLM generated code] -->|offset, limit <= 20| B[read_session_history]
    B --> C{SessionHistoryToolHost}
    C --> D[SessionHistory messages]
    C -->|whole-message omission| E[truncated / skipped_ordinal]
    C --> F[messages + next_offset + byte budget metadata]
```

The Tool enforces a fixed 256 KiB UTF-8 aggregate byte budget (`SESSION_HISTORY_RESULT_BYTE_BUDGET`, a host constant, not a `FLEET_*` setting). Messages that cannot fit are omitted whole, with `truncated`, `bytes_returned`, `byte_budget`, and optional `skipped_ordinal` continuation metadata. Its `ToolEventView` projects only paging counters, never message bodies, into RuntimeEvents.

## Integration points

- Routes under `/api/sessions` translate HTTP requests into `SessionCatalog` calls; `POST /api/sessions/{session_id}/turns` decodes `TurnInput` from the request body and the `Idempotency-Key` header (see [REST endpoints](api--rest-endpoints)).
- The Turn pipeline commits and replays `CommittedTurn` values; see [Turn commit and replay](turn-pipeline/index.md).
- `SkillSelectionRef` values stored in `TurnInput` are validated exactly by the Skills resolver; see [Skills](systems--skills).
- The TUI renders committed parts through its projection layer; primitives are summarized in [domain types](primitives).

## Entry points for modification

- New durable assistant content: add a frozen part dataclass in `committed_turn.py`, extend `CommittedPart`, the ordering bands in `CommittedTurn.__post_init__`, and both codec directions. This changes the replay contract, so coordinate with the TUI.
- Turn input limits or new fields: extend `TurnInput.__post_init__` and bump the codec schema version with a matching `_decode_vN` branch.
- History paging behavior: adjust bounds in `SessionHistoryToolHost`; keep the byte budget a host constant.

## Key source files

| File | Contents |
| --- | --- |
| `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/sessions/models.py` | `TurnInput`, codecs, records, history values |
| `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/sessions/committed_turn.py` | `CommittedTurn`, all parts, `CommittedTurnCodec` |
| `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/sessions/catalog.py` | `SessionCatalog` protocol, paged values, `SequenceCursor` |
| `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/sessions/history_tools.py` | `read_session_history` Tool host and event views |
| `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/sessions/errors.py` | Session domain errors |

## Related pages

- [Architecture](overview--architecture)
- [Turn pipeline index](turn-pipeline/index.md)
- [Domain primitives](primitives)
