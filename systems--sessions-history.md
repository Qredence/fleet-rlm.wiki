# Sessions, history, and replay
Active contributors: Zachary BENSALEM

Fleet separates a durable **Session** from the execution attempt that produces
one Turn. A Session is owned by the deterministic local User and Workspace
scope; its ordered records are the source for the Sessions API and for
subsequent Turn context. A Run, Sandbox, interpreter trajectory, and SSE
connection are not replay stores.

## Session catalog

`SessionRecord` contains the Session identity, owner scope, status, title,
checkpoint version, and timestamps. The catalog supports:

- create with a trimmed title, defaulting to `New Session`;
- list with `active`/`archived` filtering, title search, offset, and a maximum
  page size of 100;
- get by ID with ownership enforced by both User and Workspace; and
- patch title or status, where status is `active` or `archived`.

Archiving is a catalog state change, not deletion. A Session's Turn history
remains addressable while the Session is archived.

## Ordered durable records

Successful Turns append two records in sequence order: the user input and the
assistant's canonical committed result. The SQL and in-memory stores advance
the Session checkpoint during the same successful commit that records the
Turn. The user input is versioned JSON:

```json
{
  "schema_version": 2,
  "text": "inspect the report",
  "attachment_ids": [],
  "skill_selections": []
}
```

Input validation rejects blank text, more than 100,000 characters, duplicate
Attachments, more than 32 Attachments, duplicate Skill IDs, or more than four
Skill selections. The fingerprint includes the ordered text, Attachment IDs,
and exact expected Skill versions, so idempotency cannot silently reuse a Turn
with different resources. A no-Skill v2 request also accepts the legacy v1
fingerprint for baseline compatibility.

The assistant side is a `CommittedTurn` with schema version 1. Its closed
`AssistantPart` vocabulary includes reasoning, generated code, interpreter
output, Tool calls, Skill and Attachment evidence, warnings, Artifacts,
usage, structured results, and exactly one final text part. Parts are ordered
by semantic bands: execution evidence, Artifacts, usage, structured result,
then final text. Unknown fields and malformed nested JSON fail closed.

## Replay and reload

`GET /api/sessions/{session_id}/turns` returns canonical UI messages projected
from the ordered user and assistant records. This is a reload projection, not
a re-execution. It may expose the same semantic evidence in a UI message shape
as the live stream, but it does not reuse SSE frames or DSPy trajectory objects.

```mermaid
sequenceDiagram
    participant Client
    participant Catalog
    participant Commit as Turn Commit
    participant Replay as CommittedTurn projection
    Client->>Catalog: GET /api/sessions/{id}/turns
    Catalog-->>Replay: ordered user + assistant records
    Replay-->>Client: paged UI messages
    Client->>Commit: successful Run
    Commit->>Catalog: append records + checkpoint
```

Turn pages use `limit` up to 200 and an `after_sequence` cursor. The response
returns `next_after_sequence`; clients continue from that sequence rather than
assuming database offsets are stable.

## History available to the RLM

The current request and bounded Session context are passed in the initial
Signature input. Older committed messages are deliberately not copied into
that initial payload. A Run receives one authorized
`read_session_history(offset, limit)` host Tool when older evidence is needed.
It accepts offsets at or above zero and limits from 1 through 20.

The Tool enforces a fixed 256 KiB UTF-8 aggregate result budget. It returns
whole messages only, with `next_offset`, `total`, `has_more`, `done`,
`truncated`, `bytes_returned`, and `byte_budget`. A single message larger than
the budget is omitted and identified by `skipped_ordinal`; the continuation
cursor still advances. Tool event views expose only offsets, counts, cursor
state, and byte metadata, never message bodies.

History is therefore intentional: self-contained requests do not pay for
history reads, while a multi-turn request can page older committed evidence
without making the initial Signature unbounded.

## Public boundary

| Operation | Contract |
| --- | --- |
| `POST /api/sessions` | Create an active Session |
| `GET /api/sessions` | Filtered, offset-paged catalog |
| `GET /api/sessions/{id}` | Owned Session metadata |
| `PATCH /api/sessions/{id}` | Title/status update |
| `GET /api/sessions/{id}/turns` | Sequence-cursor replay projection |
| `read_session_history` | Run-scoped bounded retrieval of older committed messages |

User and assistant message bodies are only returned through owned Session
surfaces. Storage paths, provider IDs, claims, and private Run files never
appear in the public Session payload.

## Source map

| Responsibility | Source |
| --- | --- |
| Session values and versioned Turn input | `src/fleet_rlm/sessions/models.py` |
| Durable committed part vocabulary | `src/fleet_rlm/sessions/committed_turn.py` |
| Pydantic durable assistant parts | `src/fleet_rlm/sessions/assistant_parts.py` |
| History Tool and 256 KiB budget | `src/fleet_rlm/sessions/history_tools.py` |
| Session HTTP translation | `src/fleet_rlm/api/routes/sessions.py` |
| Session catalog persistence | `src/fleet_rlm/persistence/repositories/session_catalog.py` |
| Replay contract tests | `tests/contracts/backend/test_rlm_history_retrieval.py` |
| Session API tests | `tests/contracts/backend/test_sessions_api.py` |

See [Turn execution](features--turn-execution), [idempotency and
cancellation](features--idempotency-cancellation), and [artifacts and
attachments](primitives--artifacts-and-attachments).
