# Sessions and history
Active contributors: Zachary BENSALEM


## Purpose

This page covers the Session domain in `src/fleet_rlm/sessions/`: the Session catalog, Turn input, the durable assistant-part vocabulary, and the committed-turn codec that makes `CommittedTurn` the only replay source for Session history. A Session is a conversation container that owns an ordered sequence of committed Turns. History is never built from live stream state; it is reconstructed strictly from committed rows, and the model reads it through the bounded `read_session_history` tool.

## Directory layout

```
src/fleet_rlm/sessions/
├── __init__.py
├── assistant_parts.py        # closed Pydantic AssistantPart discriminated union
├── catalog.py                # SessionCatalog protocol, SequenceCursor, turn paging
├── committed_turn.py         # CommittedTurn aggregate + strict JSON codec
├── errors.py                 # SessionNotFoundError and friends
├── history_tools.py          # SessionHistoryToolHost -> read_session_history
└── models.py                 # TurnInput, SessionHistory, Session/Turn records
```

Related routes live in `src/fleet_rlm/api/routes/sessions.py` and the persistence adapters in `src/fleet_rlm/persistence/repositories/session_catalog.py` and `src/fleet_rlm/persistence/repositories/turns.py`.

## Key abstractions

| Type | File | Description |
| --- | --- | --- |
| `CommittedTurn` | `src/fleet_rlm/sessions/committed_turn.py` | The sole durable semantic result of one successful Run; a frozen aggregate of ordered `CommittedPart` values. |
| `CommittedPart` | `src/fleet_rlm/sessions/committed_turn.py` | Frozen dataclass union of the 13 durable part kinds (step, reasoning, code, output, tool_call, skill, attachment, warning, status, artifact, usage, structured_result, text). |
| `CommittedTurnCodec` | `src/fleet_rlm/sessions/committed_turn.py` | Strict versioned JSON codec; adds the committed envelope and canonical band-order validation. |
| `AssistantPart` | `src/fleet_rlm/sessions/assistant_parts.py` | Closed Pydantic discriminated union (`discriminator="type"`) validating durable assistant content on write. |
| `assistant_part_to_model` / `assistant_part_from_model` | `src/fleet_rlm/sessions/assistant_parts.py` | Project runtime parts into canonical Pydantic contracts and back. |
| `TurnInput` | `src/fleet_rlm/sessions/models.py` | Version-2 user input; produces a SHA-256 fingerprint for idempotency binding. |
| `SessionHistory` | `src/fleet_rlm/sessions/models.py` | Immutable tuple of `HistoryMessage` (user/assistant). |
| `SessionCatalog` | `src/fleet_rlm/sessions/catalog.py` | Protocol for create/list/get/update/archive and turn paging. |
| `SequenceCursor` | `src/fleet_rlm/sessions/catalog.py` | An actual append-only turn sequence cursor, never an offset. |
| `SessionHistoryToolHost` | `src/fleet_rlm/sessions/history_tools.py` | Binds the `read_session_history` tool with a fixed byte budget. |
| `SqlAlchemySessionCatalog` | `src/fleet_rlm/persistence/repositories/session_catalog.py` | SQL read-oriented catalog adapter. |
| `InMemorySessionCatalog` | `src/fleet_rlm/persistence/repositories/session_catalog.py` | In-memory catalog sharing authoritative Turn state registration. |

## How it works

A Turn starts when the API validates user input into a `TurnInput` and binds it to an idempotency key through the Run claim machinery (see the [Turn pipeline](turn-pipeline/index.md)). The run executes inside Daytona, and on success `RunLifecycle.finish()` builds a `CommittedTurn`. The committed aggregate is serialized with `CommittedTurnCodec.encode`, which routes each part through `assistant_part_payload` in `src/fleet_rlm/sessions/assistant_parts.py` to validate it against the closed Pydantic vocabulary before persistence writes it to the `committed_turn_json` column of a Turn row.

```mermaid
flowchart TD
    U[Turn input] --> T[TurnInput<br/>fingerprint]
    T --> R[RunLifecycle.finish]
    R --> CT[CommittedTurn]
    CT --> C[CommittedTurnCodec.encode]
    C --> AP[assistant_part_payload<br/>assistant_parts.py]
    AP --> DB[Turn row committed_turn_json]
    DB --> D[CommittedTurnCodec.decode]
    D --> CR[AssistantTurnRecord]
    CR --> H[read_session_history bounded pages]
    DB --> S[Session turn paging<br/>catalog.py / repositories]
```

The codec is strict about ordering. `CommittedTurn.__post_init__` requires parts to appear in canonical bands: execution parts first (step, reasoning, code, output, tool_call, skill, attachment, warning, status), then at most the artifact band, then exactly one `UsagePart`, then at most one `StructuredResultPart`, then exactly one final `TextPart`. The final text is non-blank by construction.

History reads are separate from the raw rows. `read_session_history` in `src/fleet_rlm/sessions/history_tools.py` returns a bounded page of canonical messages: each selected message is at most the 256 KiB aggregate budget (`SESSION_HISTORY_RESULT_BYTE_BUDGET = 262_144`). Whole messages that exceed the remaining budget are omitted, never truncated. The result carries continuation metadata: `truncated`, `bytes_returned`, `byte_budget`, `skipped_ordinal`, `next_offset`, `total`, `has_more`, and `done`. The `offset`/`limit` cursor lets the model page through older committed messages on demand; `limit` is capped at 20. The tool only exposes `ordinal`, `role`, and `content` for each message, and its event view projects only bounded metadata.

## Integration points

- **Persistence**: `CommittedTurnCodec` is used by `src/fleet_rlm/persistence/repositories/session_catalog.py` (`turns()` decodes stored rows) and `src/fleet_rlm/persistence/repositories/turns.py` (commit writes the JSON). Alembic owns the schema; see [Persistence](systems--persistence).
- **TUI projection**: `src/fleet_rlm/api/routes/sessions.py` turns `AssistantTurnRecord` into UI messages via `assistant_turn_to_ui_message`; the client reloads durable history from these committed rows.
- **Run lifecycle**: `RunLifecycle.finish()` in `src/fleet_rlm/chat/run_lifecycle.py` owns the atomic Turn commit that produces a `CommittedTurn`.
- **Attachments and skills**: `TurnInput` carries selected `attachment_ids` and version-pinned `skill_selections`; see [Attachments feature](features--attachments) and the [Skills](systems--skills) page.

## Entry points for modification

- Add a new durable part kind in `src/fleet_rlm/sessions/committed_turn.py` (the dataclass union and band validation) and its matching model in `src/fleet_rlm/sessions/assistant_parts.py` (the union plus `to_model`/`from_model`), then update the codec band rules.
- Change the history read contract or byte budget in `src/fleet_rlm/sessions/history_tools.py` (`SESSION_HISTORY_RESULT_BYTE_BUDGET`) and the `read_session_history` tool definition.
- Change turn paging semantics in `src/fleet_rlm/sessions/catalog.py` (`SequenceCursor`, `SessionCatalog`) and the SQL adapter in `src/fleet_rlm/persistence/repositories/session_catalog.py`.
- Change Session CRUD routes in `src/fleet_rlm/api/routes/sessions.py`.

## Key source files

| File | Role |
| --- | --- |
| `src/fleet_rlm/sessions/committed_turn.py` | `CommittedTurn` aggregate, `CommittedPart` union, strict JSON codec. |
| `src/fleet_rlm/sessions/assistant_parts.py` | Closed Pydantic `AssistantPart` discriminated union and conversion functions. |
| `src/fleet_rlm/sessions/models.py` | `TurnInput`, `SessionHistory`, and Session/Turn record values. |
| `src/fleet_rlm/sessions/catalog.py` | `SessionCatalog` protocol and `SequenceCursor`. |
| `src/fleet_rlm/sessions/history_tools.py` | `SessionHistoryToolHost` and the bounded `read_session_history` tool. |
| `src/fleet_rlm/persistence/repositories/session_catalog.py` | SQL and in-memory Session catalog adapters. |
| `src/fleet_rlm/persistence/repositories/turns.py` | Run/Turn state adapters that persist and replay committed Turns. |
