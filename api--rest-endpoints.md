# REST endpoints

This page is the full endpoint inventory of the Fleet RLM HTTP API, grouped by route file under `src/fleet_rlm/api/routes/`. The generated `openapi.yaml` is the source of truth. All scoped routes resolve the process-local identity through `LocalScopeDep` (`src/fleet_rlm/api/local_scope.py`); none of them accept callers who choose a user, workspace, session, volume, or sandbox outside their own path parameters.

## Turns (`src/fleet_rlm/api/routes/turns.py`)

| Method | Path | Purpose | Notes |
| --- | --- | --- | --- |
| POST | `/api/sessions/{session_id}/turns` | Open one idempotent Turn and stream it over SSE | Requires the `Idempotency-Key` header (1–128 chars). Body is `CreateTurnRequest`: `text` (1–100,000 chars), up to 32 unique `attachment_ids`, and up to 4 unique `skill_selections` (each an `id` plus version-pinned `expected_version`). Responses: 200 SSE stream, 422 for malformed bodies, 503 while composition installs. Claim/preparation failures arrive as in-stream error + finish chunks, not HTTP statuses. |

## Sessions (`src/fleet_rlm/api/routes/sessions.py`)

| Method | Path | Purpose | Notes |
| --- | --- | --- | --- |
| POST | `/api/sessions` | Create a Session | Body `{title?}`; blank titles become "New Session", capped at 255 chars. |
| GET | `/api/sessions` | List owned Sessions | Query: `status` (active/archived), `search` (title contains), `limit` (1–100, default 20), `offset`. Returns `SessionListResponse` with `has_more`. |
| GET | `/api/sessions/{session_id}` | Read one Session | 404 `session_not_found`. |
| PATCH | `/api/sessions/{session_id}` | Rename or archive | Body `SessionPatchRequest` (`title?`, `status?`); at least one field required. Errors: 422 `session_no_fields`, `session_title_empty`, `session_status_invalid`, `invalid_request`. |
| GET | `/api/sessions/{session_id}/turns` | Read committed Turn history | Query: `limit` (1–200, default 50), `after_sequence` cursor. Returns `SessionTurnPageResponse` of AI-SDK-shaped `UIMessageResponse` items projected by `src/fleet_rlm/api/ui_message.py`. Only committed turns appear; cancelled attempts persist as a bounded tombstone. |

## Attachments (`src/fleet_rlm/api/routes/attachments.py`)

| Method | Path | Purpose | Notes |
| --- | --- | --- | --- |
| POST | `/api/attachments` | Upload one durable Attachment | Multipart `attachment` file field; missing filename becomes `upload.bin`. Errors: 400 `attachment_invalid`, 503 `attachment_unavailable`. |
| GET | `/api/attachments/{attachment_id}` | Read owned Attachment metadata | Returns `AttachmentResponse` (id, filename, content_type, byte_size, checksum_sha256). 404 `attachment_not_found`. |

## Artifacts (`src/fleet_rlm/api/routes/artifacts.py`)

There is no `POST /api/artifacts`: Artifacts become public only through Turn Commit after the host-mediated `create_artifact` tool stages a private candidate (see [Artifacts publication](features--artifacts-publication)).

| Method | Path | Purpose | Notes |
| --- | --- | --- | --- |
| GET | `/api/artifacts/{artifact_id}` | Read committed Artifact metadata | Returns `ArtifactResponse` (id, session_id, run_id, kind, title, media_type, byte_size, checksum_sha256). |
| GET | `/api/artifacts/{artifact_id}/content` | Download verified bytes | Response carries `Content-Disposition` with a sanitized filename by kind (`.txt`/`.md`/`.json`), quoted SHA-256 `ETag`, and `X-Content-Type-Options: nosniff`. Errors: 404 `artifact_not_found`, 503 `artifact_unavailable`. |

## Runs (`src/fleet_rlm/api/routes/runs.py`)

| Method | Path | Purpose | Notes |
| --- | --- | --- | --- |
| PUT | `/api/runs/{run_id}/cancellation` | Request Run cancellation | Returns `{run_id, state}` where state is `requested`, `already_requested`, or `already_terminal`; the PUT itself is idempotent. 404 `run_not_found`. See [Idempotency and cancellation](features--idempotency-cancellation). |

## Skills (`src/fleet_rlm/api/routes/skills.py`)

| Method | Path | Purpose | Notes |
| --- | --- | --- | --- |
| GET | `/api/skills` | List bundled Skill Cards | Optional `q` query ranks by term matches in name plus description. Returns `SkillCardResponse` metadata only: no instructions bodies. |
| GET | `/api/skills/{skill_id}` | Read one Skill Card | 404 `skill_not_found`. |

## Workspace files (`src/fleet_rlm/api/routes/workspace_files.py`)

These routes expose only the independent `files/` root of the LocalScope Workspace. There is no rename. Mutations accept an optional `expected_sha256` precondition; stale preconditions return 409 `workspace_file_conflict`.

| Method | Path | Purpose | Notes |
| --- | --- | --- | --- |
| GET | `/api/files` | List entries | Query: `path` (default `.`), `limit`, `after` cursor. Returns `WorkspaceFileListResponse` with `truncated` and `next_cursor`. |
| GET | `/api/files/stat` | File metadata and SHA-256 | Query: `path`. 404 `workspace_file_not_found`. |
| GET | `/api/files/content` | Read one bounded UTF-8 page | Query: `path`, `cursor`, `max_chars`. Returns `WorkspaceFileReadResponse` with `next_cursor` and `eof`. |
| PUT | `/api/files/content` | Create or explicitly overwrite | Body `WorkspaceFileWriteRequest` (`path`, `content`, `overwrite`, `expected_sha256?`). |
| POST | `/api/files/append` | Append UTF-8 text | Body `WorkspaceFileAppendRequest`. |
| PATCH | `/api/files/content` | Unique find/replace | Body `WorkspaceFilePatchRequest` (`old` must occur exactly once, else 409). Returns the fresh checksum for precondition chaining. |
| DELETE | `/api/files/content` | Delete one file or one empty directory | Body `WorkspaceFileDeleteRequest`; non-empty directories return 409. |

## Volume (`src/fleet_rlm/api/routes/volume.py`)

| Method | Path | Purpose | Notes |
| --- | --- | --- | --- |
| GET | `/api/volume/tree` | Read-only logical volume view | Query: `root` (default `.`, confined under the configured volume mount path; escapes fail with 400 `volume_tree_invalid`), `max_depth` (1–32, default 8), `max_files` (1–10,000, default 2,000). Returns `VolumeTreeResponse` with mount-relative `paths`, `directories` (the five workspace roots at `.`), and `truncated`. |

## Settings (`src/fleet_rlm/api/routes/settings.py`)

Loopback-only; see [Policy and settings](api--policy-and-settings).

| Method | Path | Purpose | Notes |
| --- | --- | --- | --- |
| GET | `/api/settings` | Read the editable policy snapshot | Returns `SettingsPolicyResponse` with `revision`, `active_profile`, `default_profile`, `available_profiles`, and per-scope editable fields. |
| PATCH | `/api/settings` | Update default profile or one field | Body `SettingsPolicyPatchRequest` with a 64-hex `revision` and either `profile` or `scope` + `path` + `value`. 409 `settings_revision_conflict` on stale revisions; 422 `settings_policy_invalid` on unsupported fields or invalid values. |

## Key schemas

Schemas live in `src/fleet_rlm/api/schemas.py`; request models forbid extra fields.

| Schema | Kind | Key points |
| --- | --- | --- |
| `CreateTurnRequest` | request | `text`, `attachment_ids` (≤32, unique), `skill_selections` (≤4, unique ids) |
| `SkillSelectionRequest` | request | `id` UUID plus printable, pattern-validated `expected_version` |
| `SessionListResponse` / `SessionDetailResponse` | response | `id`, `title`, `status`, `checkpoint_version`, ISO timestamps |
| `SessionTurnPageResponse` | response | `UIMessageResponse` items plus `next_after_sequence` cursor |
| `UIMessagePart` | response | Discriminated reload-part union (`text`, `reasoning`, `dynamic-tool`, `step-start`, `data-*`) used by committed history |
| `AttachmentResponse` / `ArtifactResponse` | response | Public metadata only; never host or volume paths |
| `SkillCardResponse` | response | Bounded discovery metadata: id, name, description, scope, version, trust, affordances, resources_available |
| Workspace file request/response models | both | Path-capped (1,024 chars) bodies, `expected_sha256` precondition fields |
| `SettingsPolicyResponse` / `SettingsPolicyPatchRequest` | both | Revision-pinned policy editor contract |

Error responses use the closed `{"code", "message"}` shape built by `http_error` in `src/fleet_rlm/api/errors.py`; while lifespan composition is incomplete, scoped routes return 503 `turn_unavailable`. Client-facing failures are sanitized: no raw exceptions, stack traces, credentials, or provider internals. Streaming details are on the [SSE stream](api--sse-stream) page, and the events behind the stream are described in [Runtime events](primitives--runtime-events).
