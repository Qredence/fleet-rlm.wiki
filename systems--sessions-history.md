# Sessions and history
Active contributors: Zachary BENSALEM, Zochory

## Purpose

This page covers the durable conversation model in `src/fleet_rlm/sessions/`: the Session catalog, validated Turn input, the versioned Committed Turn aggregate, the closed AssistantPart vocabulary, and the bounded `read_session_history` tool that lets a running RLM page in older committed messages. `CommittedTurn` is the only replay source for a successful Turn; nothing else is durably projected from a Run.

## Directory layout

```
src/fleet_rlm/sessions/
├── __init__.py
├── assistant_parts.py        # closed Pydantic AssistantPart discriminated union
├── catalog.py                # SessionCatalog protocol, SequenceCursor, pages
├── committed_turn.py         # CommittedTurn aggregate + CommittedTurnCodec (schema_version 1)
├── errors.py                 # SessionError, SessionNotFoundError, SessionAccessDeniedError
├── history_tools.py          # SessionHistoryToolHost with 256 KiB byte budget
└── models.py                 # TurnInput, TurnInputCodec, SessionRecord, SessionHistory
```

## Key abstractions

| Type | File | Description |
| --- | --- | --- |
| `TurnInput` | `src/fleet_rlm/sessions/models.py` | Version-2 user input (text, attachment ids, skill selections) with SHA-256 claim fingerprint. |
| `TurnInputCodec` | `src/fleet_rlm/sessions/models.py` | Strict v1/v2 decoder for stored Turn input rows. |
| `SessionCatalog` (Protocol) | `src/fleet_rlm/sessions/catalog.py` | Read-oriented catalog: create/list/get/update/archive plus cursor-paged turns. |
| `SequenceCursor` | `src/fleet_rlm/sessions/catalog.py` | Append-only turn cursor; an actual sequence value, never an offset. |
| `CommittedTurn` | `src/fleet_rlm/sessions/committed_turn.py` | Frozen aggregate: schema_version 1, band-ordered parts, exactly one usage part and one final text part. |
| `CommittedTurnCodec` | `src/fleet_rlm/sessions/committed_turn.py` | Strict JSON codec for the durable committed envelope. |
| `AssistantPart` | `src/fleet_rlm/sessions/assistant_parts.py` | Closed Pydantic discriminated union over 13 part types; validates wire shape. |
| `SessionHistoryToolHost` | `src/fleet_rlm/sessions/history_tools.py` | Binds one authorized `SessionHistory` to a `dspy.Tool` with a 256 KiB result budget. |

## How it works

A user request becomes a `TurnInput` (`src/fleet_rlm/sessions/models.py`). Validation enforces non-blank text up to 100,000 characters, at most 32 distinct attachments, and at most 4 distinct skill selections. `canonical_json` builds stable versioned JSON and `fingerprint` hashes it; that fingerprint binds the `Idempotency-Key` claim in `src/fleet_rlm/chat/run_claim.py`. `acceptable_fingerprints` also accepts the legacy v1 hash when a v2 input has no skill selections, so durable baseline rows written before skill selections existed still replay.

A successful Run commits exactly one `CommittedTurn`. The aggregate is frozen, versioned at `schema_version == 1`, and enforces canonical band order: execution parts (step, reasoning, code, output, tool_call, skill, attachment, warning, status), then artifact parts, then exactly one usage part, at most one structured result, and exactly one final non-blank text part. `CommittedTurnCodec` delegates the per-part wire shape to `src/fleet_rlm/sessions/assistant_parts.py`, a closed Pydantic discriminated union (discriminator `type`, `extra="forbid"`, `strict=True`). That durable vocabulary is deliberately separate from live SSE transport chunks owned by `src/fleet_rlm/api/ui_stream.py`.

```mermaid
graph TD
    REQ[User request] --> TI[TurnInput<br/>models.py]
    TI --> FP[fingerprint<br/>Idempotency claim]
    RUN[Successful Run] --> CT[CommittedTurn<br/>schema v1]
    CT --> AP[AssistantPart union<br/>assistant_parts.py]
    AP --> ROW[(durable turn row)]
    ROW --> CAT[SessionCatalog.turns<br/>catalog.py]
    ROW --> SH[SessionHistory]
    SH --> TOOL[read_session_history<br/>history_tools.py]
    TOOL --> DSPY[dspy.PythonInterpreter in sandbox]
```

Older committed messages stay behind the `read_session_history` tool for Runs that genuinely need prior-turn evidence. `SessionHistoryToolHost.read_session_history(offset, limit)` pages over an immutable authorized history with a fixed 256 KiB UTF-8 aggregate byte budget (`SESSION_HISTORY_RESULT_BYTE_BUDGET = 262_144`, a host constant and not a `FLEET_*` setting). Two bounded rules apply: a single message larger than the entire budget is omitted whole (recorded as `skipped_ordinal` with `truncated=True`), and the first message that would push the running total over the budget stops the page with `truncated=True`. Results carry `offset`, `next_offset`, `total`, `has_more`, `done`, `truncated`, `bytes_returned`, `byte_budget`, and optional `skipped_ordinal`. `event_views()` projects only bounded allowlisted fields (never raw message bodies) into tool RuntimeEvents.

## Integration points

- [Turn pipeline](turn-pipeline/index.md) — `RunLifecycle.finish()` commits the `CommittedTurn` through the claim store in one atomic transaction.
- [Canonical events](features--canonical-events) — the part types mirror the closed 20-kind RuntimeEvent vocabulary from `src/fleet_rlm/rlm/events.py`.
- [Artifacts](systems--artifacts) — committed `ArtifactPart` values reference promoted artifacts by id and checksum.
- Persistence — the SQL catalog implementing `SessionCatalog` lives in `src/fleet_rlm/persistence/repositories/`; see [Persistence](systems--persistence).
- The TUI hydrates durable turns from the same committed parts; see [Fleet TUI](applications--fleet-tui).

## Entry points for modification

- Turn input limits or fingerprinting: `src/fleet_rlm/sessions/models.py`.
- New durable part types: add to both `src/fleet_rlm/sessions/committed_turn.py` and the Pydantic union in `src/fleet_rlm/sessions/assistant_parts.py`; bump nothing until a schema version 2 is introduced.
- History budget or paging semantics: `src/fleet_rlm/sessions/history_tools.py`.
- Catalog paging or archive semantics: `src/fleet_rlm/sessions/catalog.py` and its persistence implementation.

## Key source files

| File | Role |
| --- | --- |
| `src/fleet_rlm/sessions/models.py` | TurnInput validation, fingerprints, Session/Turn records, `SessionHistory`. |
| `src/fleet_rlm/sessions/committed_turn.py` | Frozen CommittedTurn aggregate, band order, codec. |
| `src/fleet_rlm/sessions/assistant_parts.py` | Closed Pydantic AssistantPart vocabulary and conversions. |
| `src/fleet_rlm/sessions/catalog.py` | SessionCatalog protocol and sequence cursor paging. |
| `src/fleet_rlm/sessions/history_tools.py` | Bounded 256 KiB read_session_history tool host. |
| `src/fleet_rlm/sessions/errors.py` | Public-safe session domain errors (access denied maps to not-found). |
