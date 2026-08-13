# REST endpoints
Active contributors: Zachary BENSALEM


Every non-streaming public route is a JSON REST endpoint under `/api`. Turn creation is the exception and streams over SSE. All requests resolve to one deterministic process-local User and Workspace and accept no Authorization or synthetic identity headers.

## Sessions and Turns

### `POST /api/sessions/{session_id}/turns`

The only streaming route. Executes one idempotent Turn and returns the AI SDK UI v1 SSE stream. Requires an `Idempotency-Key` header (1 to 128 characters). The body is `CreateTurnRequest` in `src/fleet_rlm/api/schemas.py`: `text` (1 to 100,000 chars), `attachment_ids` (at most 32, no duplicates), and up to four unique `skill_selections`, each an exact Skill `id` plus `expected_version`. Explicit selections are authoritative for that Turn and are part of its idempotency fingerprint; omitting them lets the RLM load up to four advertised Skills progressively. Structurally malformed selections fail pre-stream with a 422 `invalid_skill_selection`. Catalog-rejected selections resolve during in-stream Turn opening and answer as a closed stream `error` chunk; both contracts avoid revealing hidden catalog entries.

The stream opens immediately with a transient `data-status` prelude (`phase=preparation`) that repeats every `runtime.heartbeat_seconds` until the Turn is claimed and prepared. Success streams Runtime Events and ends with `finish` then `[DONE]`. Claim or preparation failures project closed `error` + `finish` chunks, and cancellation projects one `abort` chunk. The Run id lives in the `start` chunk metadata, not in response headers. See [SSE stream](api--sse-stream).

### Session CRUD

| Method | Path | Purpose |
| --- | --- | --- |
| `POST` | `/api/sessions` | Create a Session (201) |
| `GET` | `/api/sessions` | List owned Sessions |
| `GET` | `/api/sessions/{session_id}` | Read one Session |
| `PATCH` | `/api/sessions/{session_id}` | Rename or archive a Session |
| `GET` | `/api/sessions/{session_id}/turns` | Read ordered committed Turn history |

Session listing accepts `status` (`active`/`archived`), `search` (title contains), `limit` (1 to 100, default 20), and `offset`. Turn history accepts `limit` (1 to 200, default 50) and `after_sequence` for cursor pagination. History rows are returned as `UIMessageResponse` objects with typed `parts`, so reloaded Turns match the live SSE shape. History is backed by the committed-only pipeline; see [Sessions and Turns](primitives--sessions-and-turns) and [Session history](systems--sessions-history).

## Attachments

| Method | Path | Purpose |
| --- | --- | --- |
| `POST` | `/api/attachments` | Upload one durable Attachment (201) |
| `GET` | `/api/attachments/{attachment_id}` | Read owned Attachment metadata |

Upload takes a multipart file and returns `AttachmentResponse` metadata (`id`, `filename`, `content_type`, `byte_size`, `checksum_sha256`) with no host or Volume paths. See [Artifacts and Attachments](primitives--artifacts-and-attachments).

## Artifacts

| Method | Path | Purpose |
| --- | --- | --- |
| `GET` | `/api/artifacts/{artifact_id}` | Read committed Artifact metadata |
| `GET` | `/api/artifacts/{artifact_id}/content` | Download verified committed Artifact bytes |

Artifact content returns raw bytes with a quoted SHA-256 `ETag`, a sanitized `Content-Disposition` filename, and `X-Content-Type-Options: nosniff`. Artifacts become public only through Turn Commit; `POST /api/artifacts` does not exist. Metadata is `ArtifactResponse` (`id`, `session_id`, `run_id`, `kind`, `title`, `media_type`, `byte_size`, `checksum_sha256`). See [Artifacts](systems--artifacts).

## Runs

| Method | Path | Purpose |
| --- | --- | --- |
| `PUT` | `/api/runs/{run_id}/cancellation` | Request durable cancellation of an owned Run |

Returns `CancellationResponse` with `run_id` and `state` in `requested`, `already_requested`, or `already_terminal`. Cancelling a live stream closes it with one terminal `abort` chunk, and the cancelled attempt persists a bounded tombstone in committed history. See [Idempotency and cancellation](features--idempotency-cancellation) and [Runs and claims](primitives--runs-and-claims).

## Skills

| Method | Path | Purpose |
| --- | --- | --- |
| `GET` | `/api/skills` | List bounded system Skill Cards |
| `GET` | `/api/skills/{skill_id}` | Read one bounded system Skill Card |

`list_skills` accepts an optional `q` ranking query and returns metadata only (`id`, `name`, `description`, `scope`, `version`, `trust`, `affordances`, `resources_available`) with no instructions body. See [Skills and Profiles](primitives--skills-and-profiles).

## Volume

| Method | Path | Purpose |
| --- | --- | --- |
| `GET` | `/api/volume/tree` | List relative file paths from the mounted Workspace Volume |

This is a Daytona-only, read-only logical view, not a general filesystem browser. It accepts `root` (default `.`), `max_depth` (1 to 32), and `max_files` (1 to 10,000, default 2,000), escapes the Volume mount fail closed, and returns `paths`, `directories`, and `truncated`. See [Daytona runtime](systems--daytona-runtime).

## Workspace files

The files API always resolves the process-local Workspace. Callers cannot select a Workspace or address Volume, Sandbox, Attachment, Artifact, Session, or Run identifiers. It exposes only the durable `files/` root, has no rename operation, and each mutation accepts an optional `expected_sha256` precondition.

| Method | Path | Purpose |
| --- | --- | --- |
| `GET` | `/api/files` | List the independent `files/` namespace |
| `GET` | `/api/files/stat` | Read file metadata and SHA-256 |
| `GET` | `/api/files/content` | Read one bounded UTF-8 page |
| `PUT` | `/api/files/content` | Create or explicitly overwrite a UTF-8 file |
| `POST` | `/api/files/append` | Append UTF-8 text |
| `PATCH` | `/api/files/content` | Replace one unique `old` fragment with `new` |
| `DELETE` | `/api/files/content` | Delete one file or one empty directory |

List accepts `path`, `limit`, and `after`. Read accepts `path`, `cursor`, and `max_chars`. Stale preconditions return `409`; `DELETE` on a non-empty directory returns `409`; `PATCH` requires the old text to occur exactly once (absent or ambiguous matches return `409`) and returns the fresh content checksum for precondition chaining. See [Workspace files](systems--files-workspace).

## Settings

| Method | Path | Purpose |
| --- | --- | --- |
| `GET` | `/api/settings` | Read non-secret TOML policy from a loopback client |
| `PATCH` | `/api/settings` | Revision-update non-secret `config/fleet.toml` policy |

Both require a loopback client and never display `.env` values or referenced secret values. See [Settings and policy](api--policy-and-settings).

## Common behavior

Malformed request bodies fail as ordinary HTTP errors before any SSE stream opens. Error responses use the closed `ErrorResponse` shape with `status`, `correlationId`, and `code`, installed by `src/fleet_rlm/api/errors.py`. Provider exceptions, credentials, Skill instructions, resource bodies, and storage paths never enter public responses. The OpenAPI document at the repo root (`openapi.yaml`) and the generated TUI types are the authoritative contract; `docs/reference/http-api.md` is the human-readable companion.

## Key source files

| File | Role |
| --- | --- |
| `src/fleet_rlm/api/routes/turns.py` | SSE Turn creation route |
| `src/fleet_rlm/api/routes/sessions.py` | Session CRUD and Turn history |
| `src/fleet_rlm/api/routes/attachments.py` | Attachment upload and metadata |
| `src/fleet_rlm/api/routes/artifacts.py` | Artifact metadata and content download |
| `src/fleet_rlm/api/routes/runs.py` | Run cancellation |
| `src/fleet_rlm/api/routes/skills.py` | Skill Card discovery |
| `src/fleet_rlm/api/routes/volume.py` | Read-only Volume tree |
| `src/fleet_rlm/api/routes/workspace_files.py` | Workspace `files/` operations |
| `src/fleet_rlm/api/routes/settings.py` | Loopback-only settings policy |
| `src/fleet_rlm/api/schemas.py` | Request and response models for all routes |
