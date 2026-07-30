# Sessions and turns

A Session is the durable conversation container, and a Turn is one user request plus its result. The frozen `CommittedTurn` is the only authoritative record of what a successful Run produced.

## Session

The domain type `SessionRecord` in `src/fleet_rlm/sessions/models.py` carries an id, owning user and workspace, status, title, and a monotonically increasing `checkpoint_version`. The checkpoint version is the Session's commit counter: a Turn Commit raises it by one, so Sessions serialize successful writes. On disk, `SessionRow` in `src/fleet_rlm/persistence/models.py` (table `fleet_sessions`) mirrors the record and is indexed by workspace and update time for paged browsing through the Session Catalog.

## Turn input

`TurnInput` in `src/fleet_rlm/sessions/models.py` is the version-2 user payload: stripped non-blank text capped at 100,000 characters, up to 32 unique Attachment ids, and up to 4 unique `SkillSelectionRef` selections. Validation failures raise `TurnInputValidationError`. The input's `canonical_json` is stable, sorted JSON, and its `fingerprint` is the SHA-256 of that JSON. The fingerprint binds an idempotency key to one exact input, and `acceptable_fingerprints` also accepts a legacy schema-version-1 fingerprint for inputs without Skill selections so durable baseline rows still replay. `TurnInputCodec` encodes and strictly decodes v1 and v2 payloads for the durable store.

## Committed turn

`CommittedTurn` in `src/fleet_rlm/sessions/committed_turn.py` is a schema-version-1 aggregate of twelve frozen part kinds: `step`, `reasoning`, `code`, `output`, `tool_call`, `skill`, `attachment`, `warning`, `artifact`, `usage`, `structured_result`, and `text`. Its invariants, checked in `__post_init__`:

- Parts follow a canonical band order: execution parts first, then artifact usage marker, then exactly one `usage` part, then at most one `structured_result`, and exactly one final `text` part as the last element.
- Tool calls must be internally consistent: a `completed` call has no error and a `failed` call requires one; inputs and outputs are deep-frozen into immutable JSON values.
- Artifact parts carry kind, media type, byte size, and a 64-character lowercase hex SHA-256 checksum.

`CommittedTurnCodec` is the strict JSON codec with exact field sets per part type. `assistant text` is always the last TextPart via the lazy `CommittedTurn.text` property, and `structured_result` thaws back to plain Python values. A successful Daytona Run may also retain a private commit-gated `result.json` derivative from `src/fleet_rlm/result_snapshot.py`, but that derivative is not an Artifact and is not an API resource; the CommittedTurn remains the sole replay source.

## Turn records and rows

A Turn writes two rows through `TurnRow` (table `fleet_turns`): a user row holding `user_input_json` and an assistant row holding `committed_turn_json`. A SQL check constraint enforces the role shape, a unique constraint orders rows by `(session_id, sequence)`, and another pins both roles to one `run_id`. The domain views are `UserTurnRecord`, `AssistantTurnRecord`, and the read-only `HistoryMessage`/`SessionHistory` projection in `src/fleet_rlm/sessions/models.py`. History reads run through the Session-scoped `read_session_history` Tool with a fixed 256 KiB aggregate budget, using whole-message omission and continuation metadata.

## Lifecycle

Submitting `POST /api/sessions/{session_id}/turns` with an `Idempotency-Key` creates the [Run](primitives--runs-and-claims) claim, executes the RLM, streams evidence, and commits atomically; a successful commit writes the Turn rows and promotes Artifacts. For deeper mechanics see [Sessions and history](systems--sessions-history) and the [Turn pipeline](systems--turn-pipeline).
