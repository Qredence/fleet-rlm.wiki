# REST endpoints

This page lists every HTTP endpoint per router with request and response models. All models come from `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/api/schemas.py`; all 4xx and 5xx responses use the closed `ErrorResponse {code, message}` shape from `api/errors.py`.

## Turns: `api/routes/turns.py`

| Method | Path | Request | Response | Errors |
| --- | --- | --- | --- | --- |
| POST | `/api/sessions/{session_id}/turns` | `CreateTurnRequest` + `Idempotency-Key` header | SSE stream of `FleetUIMessageChunk` (see [SSE stream](api--sse-stream)) | 404 `session_not_found`, 409 `turn_in_progress` / `idempotency_mismatch`, 422 `invalid_skill_selection` / `invalid_request`, 503 `turn_unavailable`, 504 `turn_preparation_timeout` |

`CreateTurnRequest` is `extra="forbid"`: `text` (1 to 100,000 chars, non-whitespace), `attachment_ids` (max 32 unique UUIDs), and `skill_selections` (max 4 unique `SkillSelectionRequest` entries, each an `id` plus a version-pinned `expected_version`). The endpoint prepares the Turn before FastAPI commits the SSE response, so protocol headers (`x-vercel-ai-ui-message-stream: v1`, `X-Fleet-Run-ID`) are set only after preparation succeeds. Failures before streaming return JSON errors with `X-Request-ID` and `X-Correlation-ID` headers.

## Sessions: `api/routes/sessions.py`

| Method | Path | Request | Response | Errors |
| --- | --- | --- | --- | --- |
| POST | `/api/sessions` | `SessionCreateRequest` (`title` optional, max 255) | 201 `SessionDetailResponse` | - |
| GET | `/api/sessions` | Query: `status`, `search`, `limit` (1-100, default 20), `offset` | `SessionListResponse` (`items`, `total`, `has_more`) | - |
| GET | `/api/sessions/{session_id}` | - | `SessionDetailResponse` | 404 session not found |
| PATCH | `/api/sessions/{session_id}` | `SessionPatchRequest` (`title`, `status` in `active`/`archived`) | `SessionDetailResponse` | 404, 422 no fields / empty title / bad status |
| GET | `/api/sessions/{session_id}/turns` | Query: `limit` (1-200, default 50), `after_sequence` | `SessionTurnPageResponse` (`items` of `UIMessageResponse`, `next_after_sequence`) | 404 |

Turn history rows are converted to AI SDK UI message shape by `api/ui_message.py`: user rows become `UIMessageResponse` with a `text` part, assistant rows carry the closed part vocabulary (`text`, `reasoning`, `dynamic-tool`, `step-start`, and the `data-*` types) plus optional metadata.

## Attachments: `api/routes/attachments.py`

| Method | Path | Request | Response | Errors |
| --- | --- | --- | --- | --- |
| POST | `/api/attachments` | multipart `attachment` file | 201 `AttachmentResponse` | 400 `attachment_invalid`, 503 `attachment_unavailable` |
| GET | `/api/attachments/{attachment_id}` | - | `AttachmentResponse` | 404 `attachment_not_found`, 503 |

`AttachmentResponse` is metadata only (`id`, `filename`, `content_type`, `byte_size`, `checksum_sha256`); storage references stay private.

## Artifacts: `api/routes/artifacts.py`

| Method | Path | Response | Errors |
| --- | --- | --- | --- |
| GET | `/api/artifacts/{artifact_id}` | `ArtifactResponse` | 404 `artifact_not_found`, 503 `artifact_unavailable` |
| GET | `/api/artifacts/{artifact_id}/content` | Raw bytes with `Content-Disposition`, checksum `ETag`, `nosniff` | 404, 503 |

There is no public artifact creation route; artifacts are promoted only inside the successful Turn commit (see [Artifacts](systems--artifacts)).

## Skills: `api/routes/skills.py`

| Method | Path | Response | Errors |
| --- | --- | --- | --- |
| GET | `/api/skills?q=` | `list[SkillCardResponse]` ranked by query-term matches | - |
| GET | `/api/skills/{skill_id}` | `SkillCardResponse` | 404 skill not found |

Cards expose discovery metadata only (name, description, scope, version, trust, affordances, `resources_available`); instructions load progressively inside the runtime.

## Runs: `api/routes/runs.py`

| Method | Path | Response | Errors |
| --- | --- | --- | --- |
| PUT | `/api/runs/{run_id}/cancellation` | `CancellationResponse` (`run_id`, `state` in `requested` / `already_requested` / `already_terminal`) | 404 `run_not_found` |

Cancellation is durable and idempotent against the Run row.

## Settings: `api/routes/settings.py`

Both routes are guarded by `require_loopback_client`; non-loopback or proxied requests get 403 `settings_local_only`.

| Method | Path | Request | Response | Errors |
| --- | --- | --- | --- | --- |
| GET | `/api/settings` | - | `SettingsPolicyResponse` (revision, profiles, scopes with per-field editors) | 503 `settings_unavailable` |
| PATCH | `/api/settings` | `SettingsPolicyPatchRequest` (revision hash plus either `profile` or `scope`/`path`/`value`) | `SettingsPolicyResponse` | 409 `settings_revision_conflict`, 422 `settings_policy_invalid` |

The patch is optimistic-concurrency controlled by the 64-hex `revision` returned by the GET. Only non-secret TOML policy for the next restart is editable.

## Workspace files: `api/routes/workspace_files.py` (`/api/files`)

| Method | Path | Request | Response | Errors |
| --- | --- | --- | --- | --- |
| GET | `/api/files` | Query: `path`, `limit`, `after` | `WorkspaceFileListResponse` (`entries`, `truncated`, `next_cursor`) | 400/404/409/503 via `*_invalid`, `workspace_file_not_found`, `workspace_file_conflict`, `workspace_files_unavailable` |
| GET | `/api/files/stat` | Query: `path` | `WorkspaceFileEntryResponse` | 404 |
| GET | `/api/files/content` | Query: `path`, `cursor`, `max_chars` | `WorkspaceFileReadResponse` (paged content, `next_cursor`, `eof`) | 404 |
| PUT | `/api/files/content` | `WorkspaceFileWriteRequest` (`path`, `content`, `overwrite`, optional `expected_sha256`) | `WorkspaceFileEntryResponse` | 409 precondition mismatch |
| POST | `/api/files/append` | `WorkspaceFileAppendRequest` | `WorkspaceFileEntryResponse` | 409, 404 |

Writes and appends support optimistic concurrency through the `expected_sha256` checksum. This namespace covers only the public `files/` root of the workspace volume (see [Files and workspace](systems--files-workspace)).

## Volume: `api/routes/volume.py`

| Method | Path | Request | Response | Errors |
| --- | --- | --- | --- | --- |
| GET | `/api/volume/tree` | Query: `root`, `max_depth` (1-32), `max_files` (1-10,000) | `VolumeTreeResponse` (mount-relative `paths`, `directories`, `truncated`) | 400 `volume_tree_invalid`, 503 `volume_unavailable` |

The route clamps the requested root inside the configured volume mount path and rejects escapes.

## Key source files

- `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/api/routes/` (all routers)
- `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/api/schemas.py`
- `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/api/errors.py`
- `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/api/ui_message.py`

## See also

- [API overview](api)
- [SSE stream](api--sse-stream)
- [Sessions and history](systems--sessions-history)
