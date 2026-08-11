# REST endpoints
Active contributors: Zachary BENSALEM

The API is intentionally small and resource-oriented. All identifiers are
opaque UUIDs inside the process-local scope; clients cannot use them to select
another Workspace or address a Daytona Sandbox directly.

## Sessions and turns

| Method and path | Request | Success response | Important failures |
| --- | --- | --- | --- |
| `POST /api/sessions` | `{ "title"?: string }` | `201` Session detail (`New Session` is the default title) | `422` malformed body |
| `GET /api/sessions` | `status`, `search`, `limit` 1–100, `offset` | Paged Session summaries | `422` invalid query |
| `GET /api/sessions/{session_id}` | UUID path | Session detail | `404` `Session not found` |
| `PATCH /api/sessions/{session_id}` | `title` and/or `status` (`active`/`archived`) | Updated Session detail | `404` missing; `422` empty/invalid update |
| `GET /api/sessions/{session_id}/turns` | `limit` 1–200, optional `after_sequence` | UIMessage page and continuation cursor | `404` missing Session |
| `POST /api/sessions/{session_id}/turns` | `Idempotency-Key` (1–128 chars); body below | `200` `text/event-stream` | Structural body errors are `422`; open-time domain failures are SSE errors |

Turn bodies are closed and bounded:

```json
{
  "text": "Inspect the selected records",
  "attachment_ids": ["..."],
  "skill_selections": [
    {"id": "...", "expected_version": "1.2.0"}
  ]
}
```

`text` is 1–100,000 characters and must contain non-whitespace text. A Turn
may select at most 32 unique Attachments and at most four unique exact Skill
versions. Omitting `skill_selections` advertises the bounded catalog for
progressive loading. Supplying selections preloads and authorizes only those
IDs and versions. Structurally invalid selections return `422`; catalog
rejection is intentionally deferred into the stream as the generic
`Invalid Skill selection` error.

## Attachments and Artifacts

| Method and path | Request | Success response | Important failures |
| --- | --- | --- | --- |
| `POST /api/attachments` | Multipart `attachment` upload | `201` metadata: id, filename, type, byte size, checksum | `400` `attachment_invalid`; `503` storage unavailable |
| `GET /api/attachments/{attachment_id}` | UUID path | Owned Attachment metadata | `404` or `503` |
| `GET /api/artifacts/{artifact_id}` | UUID path | Committed Artifact metadata | `404` or `503` |
| `GET /api/artifacts/{artifact_id}/content` | UUID path | Verified bytes with media type, ETag, disposition, and `nosniff` | `404` or `503` |

There is no `POST /api/artifacts`. A host Tool creates a private Artifact
Candidate during a Turn. `RunLifecycle.finish()` validates its size and
checksum, promotes it, and publishes its identity only with a successful Turn
Commit. Failed, cancelled, timed-out, or uncommitted candidates are not API
Artifacts.

## Workspace files and Volume view

The files API is restricted to the process-local Workspace's durable `files/`
root. Paths are relative, bounded, safe-path validated, and never follow
symlinks.

| Method and path | Request or query | Success response | Important failures |
| --- | --- | --- | --- |
| `GET /api/files` | `path`, `limit`, optional `after` | Entries, truncation flag, cursor | `400` invalid; `404` missing; `503` unavailable |
| `GET /api/files/stat` | `path` | Entry metadata and SHA-256 | Same |
| `GET /api/files/content` | `path`, optional `cursor`, `max_chars` | One bounded UTF-8 page | Same |
| `PUT /api/files/content` | `path`, `content`, required `overwrite`, optional `expected_sha256` | Fresh entry metadata | `409` stale/existing conflict; `400` invalid |
| `POST /api/files/append` | `path`, `content`, optional checksum | Fresh entry metadata | `409` stale precondition; `400` invalid |
| `PATCH /api/files/content` | `path`, unique `old`, `new`, optional checksum | Fresh entry metadata and checksum | `409` absent/ambiguous old text or stale checksum |
| `DELETE /api/files/content` | `path`, optional checksum | `{ "ok": true, "path": "..." }` | `409` non-empty directory or stale checksum |
| `GET /api/volume/tree` | `root`, `max_depth` 1–32, `max_files` 1–10,000 | Logical paths and bounded directory list | `400` escape/invalid; `503` unavailable |

`DELETE` removes only a regular file or an empty directory; there is no
recursive delete. `PATCH` requires exactly one match. `expected_sha256` makes
mutations safe to chain from a prior stat/read. The Volume route is a
read-only logical view, not a general filesystem browser.

## Skills and Run cancellation

| Method and path | Request | Success response | Important failures |
| --- | --- | --- | --- |
| `GET /api/skills` | Optional ranking query `q` | Bounded system Skill Cards | `503` if catalog is unavailable |
| `GET /api/skills/{skill_id}` | UUID path | One Card, without instructions/resources | `404` `Skill not found` |
| `PUT /api/runs/{run_id}/cancellation` | No body | `{run_id, state}` where state is `requested`, `already_requested`, or `already_terminal` | `404` `Run not found` |

Cancellation is an intent on an owned Run. It does not fabricate an HTTP
success answer or expose internal provider state; the live Turn stream
terminates with `abort`, and the durable history receives a bounded tombstone.

## Policy

`GET` and `PATCH /api/settings` are documented in
[Policy and settings](api--policy-and-settings). They edit only non-secret
`config/fleet.toml` values, require a loopback client, and use a SHA-256
revision for optimistic concurrency.

## Error and readiness rules

FastAPI validates JSON shape, field bounds, UUIDs, and Skill selection
structure before a Turn SSE response starts. A route dependency requested
before composition is ready returns `503` with the closed
`turn_unavailable` contract. Once the Turn route has begun streaming, transport
status `200` is fixed: Session/claim/preparation failures become `error` plus
`finish(error)` chunks, and cancellation becomes one `abort` chunk.

Public errors use closed messages. Raw exceptions, credentials, provider URLs,
Sandbox paths, Skill instruction bodies, and storage paths are not returned.

## Source and contract tests

| Topic | Full repository-root path |
| --- | --- |
| Route implementations | `src/fleet_rlm/api/routes/` |
| Request/response schemas | `src/fleet_rlm/api/schemas.py` |
| Error mapping | `src/fleet_rlm/api/errors.py` |
| API reference contract | `docs/reference/http-api.md` |
| Session contract tests | `tests/contracts/backend/test_sessions_api.py` |
| Files contract tests | `tests/contracts/backend/test_workspace_files_api.py` |
| Skill selection tests | `tests/contracts/backend/test_turn_skill_selections_api.py` |
| Cancellation tests | `tests/contracts/backend/test_run_cancellation_api.py` |
