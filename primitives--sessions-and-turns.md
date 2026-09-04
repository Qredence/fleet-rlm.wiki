# Sessions and turns
Active contributors: Zachary BENSALEM, Zochory


## Purpose

This page catalogs the immutable value types that represent a Session, one user
Turn, and one committed assistant result. They live in
`src/fleet_rlm/sessions/`, plus the provider-neutral sandbox binding records in
`src/fleet_rlm/runtime/bindings.py`. Everything here is a frozen dataclass or a
strict Pydantic model; none of it performs I/O.

## Key abstractions

| Type | File | Description |
|------|------|-------------|
| `TurnAccess` | `src/fleet_rlm/sessions/models.py` | Authenticated `(user_id, workspace_id)` authority for one Turn. |
| `TurnInput` | `src/fleet_rlm/sessions/models.py` | Version-2 user input: non-blank `text` (≤100,000 chars), up to 32 deduplicated `attachment_ids`, up to 4 deduplicated `skill_selections` (`SkillSelectionRef`). |
| `TurnInput.fingerprint` / `acceptable_fingerprints` | `src/fleet_rlm/sessions/models.py` | SHA-256 of the canonical JSON; the claim binding for idempotency. Accepts the legacy v1 fingerprint when no Skills are selected, so an identical v2 request replays the deployed v1 baseline row. |
| `TurnInputCodec` | `src/fleet_rlm/sessions/models.py` | Strict v1/v2 JSON codec; unknown `schema_version` or field sets fail with `TurnInputValidationError`. |
| `SessionRecord` | `src/fleet_rlm/sessions/models.py` | Session identity plus `status`, `title`, and monotonically increasing `checkpoint_version`. |
| `UserTurnRecord` / `AssistantTurnRecord` | `src/fleet_rlm/sessions/models.py` | Durable turn rows: sequence, input or committed result, owning `run_id`. |
| `HistoryMessage` / `SessionHistory` | `src/fleet_rlm/sessions/models.py` | Simple role/content pairs used for context. |
| `CommittedTurn` | `src/fleet_rlm/sessions/committed_turn.py` | The sole durable semantic result of one successful Run: `schema_version = 1`, an ordered tuple of `CommittedPart`, optional `trace_id`. Invariants: canonical band order (execution parts → artifacts → exactly one usage → at most one structured result → exactly one final non-blank text at the end). |
| `CommittedPart` union | `src/fleet_rlm/sessions/committed_turn.py` | Frozen dataclass members: `StepPart`, `ReasoningPart`, `CodePart`, `OutputPart`, `ToolCallPart`, `SkillPart`, `AttachmentPart`, `WarningPart`, `StatusPart` (cancellation tombstones only), `ArtifactPart`, `UsagePart`, `StructuredResultPart`, `TextPart`. JSON payloads are frozen via `_freeze_json` into mappings/tuples. |
| `CommittedTurnCodec` | `src/fleet_rlm/sessions/committed_turn.py` | Strict envelope codec; part payloads defer to the Pydantic union in `assistant_parts.py`, then re-check band order. |
| `AssistantPart` | `src/fleet_rlm/sessions/assistant_parts.py` | Closed strict-Pydantic discriminated union (`Field(discriminator="type")`) for durable assistant content. Members: `StepAssistantPart`, `ReasoningAssistantPart`, `CodeAssistantPart`, `OutputAssistantPart`, `ToolCallAssistantPart`, `SkillAssistantPart`, `AttachmentAssistantPart`, `WarningAssistantPart`, `StatusAssistantPart`, `ArtifactAssistantPart`, `UsageAssistantPart`, `StructuredResultAssistantPart`, `TextAssistantPart`. |
| `assistant_part_payload` / `assistant_part_from_payload` | `src/fleet_rlm/sessions/assistant_parts.py` | Round-trip conversions between `CommittedPart` runtime aggregates and validated persisted JSON. |
| `SequenceCursor` | `src/fleet_rlm/sessions/catalog.py` | Append-only turn cursor (`after_sequence`), never an offset; must strictly advance. |
| `SessionPage` / `SessionTurnPage` | `src/fleet_rlm/sessions/catalog.py` | Paged catalog results. |
| `SessionCatalog` (Protocol) | `src/fleet_rlm/sessions/catalog.py` | Read/write port: create, list, get, update, archive, turns. |
| `SandboxBinding` | `src/fleet_rlm/runtime/bindings.py` | Per-session provider binding: `sandbox_id`, `volume_id`, validated `volume_subpath`, `mount_path`, `provider_state`, `last_verified_at`. |
| `validate_sandbox_binding` / `workspace_volume_subpath` / `require_scoped_volume_subpath` | `src/fleet_rlm/runtime/bindings.py` | Enforce non-zero workspace UUIDs and exactly-`workspaces/<workspace_id>` subpaths with no traversal. |

## Integration points

- `TurnInput.fingerprint` is the value the Run claim binds to the
  `Idempotency-Key`; see [runs and claims](primitives--runs-and-claims) and
  [idempotency and cancellation](features--idempotency-cancellation).
- `CommittedTurn` is the only replay source for durable assistant content; the
  live SSE transport uses a separate typed chunk union in
  `src/fleet_rlm/api/ui_stream.py` (see [runtime events](primitives--runtime-events)).
- System-level flows (history paging, 256 KiB byte budget, `read_session_history`)
  are documented in [sessions and history](systems--sessions-history).

## Entry points for modification

- Add a new durable part: extend both the `CommittedPart` union in
  `src/fleet_rlm/sessions/committed_turn.py` and the `AssistantPart` union in
  `src/fleet_rlm/sessions/assistant_parts.py`, then the codecs and the canonical
  event vocabulary ([runtime events](primitives--runtime-events)).
- Change turn-input limits: `TurnInput.__post_init__` in
  `src/fleet_rlm/sessions/models.py`; bump `schema_version` only with a
  matching `TurnInputCodec` decoder.
- Key source files: `src/fleet_rlm/sessions/models.py`,
  `src/fleet_rlm/sessions/committed_turn.py`,
  `src/fleet_rlm/sessions/assistant_parts.py`,
  `src/fleet_rlm/sessions/catalog.py`,
  `src/fleet_rlm/runtime/bindings.py`.
