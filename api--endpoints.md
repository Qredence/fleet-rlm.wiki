# Endpoint reference

The [HTTP API overview](api) describes authentication and CORS. The probes are unauthenticated; the `/api` routes use the shared bearer check when configured. Session and Memory IDs are UUIDs. Except where noted, successful requests return `200`. FastAPI errors generally use JSON `detail` (a string for an explicit application error, or a list for request validation); an error after a chat stream opens is an SSE frame instead. The app configures a 1 MiB default request body limit and a higher limit for uploads.

## Probes

- `GET /healthz` returns `{"status":"ok"}` without checking dependencies.
- `GET /readyz` returns the same JSON if the runtime and Daytona client are initialized and Postgres answers `SELECT 1`; it returns `503` if not ready. It does not make a Daytona health request or verify the model gateway or tracing backend.

## Sessions and Turns

- `GET /api/sessions` returns Sessions ordered by most recently updated. `limit` defaults to `100` and accepts `1`–`500`.
- `POST /api/sessions` creates a Session and returns `201`. The optional JSON body takes `title`, defaulting to `New session`.
- `GET /api/sessions/{session_id}` returns one Session. A Session has `id`, `title`, nullable `model_override` and `daytona_sandbox_id`, and `created_at` and `updated_at` timestamps.
- `PATCH /api/sessions/{session_id}` takes at least one of `title` or `model_override`. A supplied title must be non-null and 1–200 characters after trimming. Set `model_override` to `null` or a blank string to inherit the workspace model. The response is the updated Session.
- `DELETE /api/sessions/{session_id}` returns `204`, or `409` while a Root Run is active. It deletes the database Session and tries to delete the bound Daytona sandbox; it does not explicitly purge the Daytona Volume subpath.
- `GET /api/sessions/{session_id}/messages` returns persisted AI SDK UI messages as a JSON array of `{id, role, parts}`, not raw SSE events or the model's bounded history.
- `POST /api/sessions/{session_id}/chat` takes `{messages, pinned_skills?}` and opens the [AI SDK v1 stream](api--sse-streaming). The server extracts the last user message's text. An active Root Run can cause `409` before the stream opens. There is no separate Stop endpoint.

A missing Session returns `404`. See [Turns](features--turns) for prompting and Session model precedence.

## Workspace files

- `GET /api/sessions/{session_id}/files` returns indexed file metadata sorted by path: `id`, `session_id`, `path`, `sha256`, `size_bytes`, `kind`, and `created_at`.
- `POST /api/sessions/{session_id}/files` accepts one multipart `file` and returns `201` with its metadata. The route caps the request body at 100 MiB, including multipart overhead. It validates the filename, checks for an active Turn (`409`), writes under `files/`, and upserts the metadata for the path. An invalid filename returns `400`.
- `GET /api/sessions/{session_id}/files/{file_path}` returns indexed bytes as an `application/octet-stream` attachment with a filename. Use the workspace-relative path under `files/` or `artifacts/`. An invalid path returns `400`; a missing index entry or missing file returns `404`.

The file index is not a directory listing of the sandbox. [Workspace files](features--workspace-files) explains uploads, artifacts, and browser previews.

## Memories and Skills

- `GET /api/memories` returns Memories ordered newest first, optionally filtered by `session_id` and `approved`. `limit` defaults to `100` and accepts `1`–`500`. An omitted Session filter lists across the deployment; `session_id: null` in a returned row denotes a global Memory. Rows have `id`, `session_id`, `content`, `approved`, and `created_at`.
- `PATCH /api/memories/{memory_id}` takes `content`, `approved`, or both and returns the edited row. At least one non-null change is required. `DELETE /api/memories/{memory_id}` returns `204`. Either returns `404` for a missing Memory. There is no public create endpoint; see [Memory](features--memory).
- `GET /api/skills` returns `{name, description}` entries. `GET /api/skills/{name}` adds `body` and returns `404` for an unknown name.
- `POST /api/sessions/{session_id}/skills` takes `{path, sha256}` and returns `201` with `{name, description}`. Only an indexed `artifacts/.../SKILL.md` of kind `artifact` is eligible. The SHA-256 must be 64 lowercase hex characters and match the metadata and downloaded bytes. An oversized Skill is rejected, and a changed artifact or a conflicting Skill returns `409`. Installation writes into the deployment's Skills directory, not a Session-private registry. See [Skills](systems--skills).

## Models and Settings

- `GET /api/models` returns `{workspace_default, catalog_status, models}` with `Cache-Control: private, no-store`. The backend uses its deployment credential to query the configured gateway's `/models` and filters the catalog for text-capable entries. Each returned model has `id` (prefixed with `openai/`) and `label`. `catalog_status` is `ready`, `unavailable` for a failed lookup, or `unconfigured` when no base URL is set. The workspace default is present even when the catalog is empty. The catalog is not a server-side allowlist for Session model overrides.
- `GET /api/settings` returns `{effective, defaults, overrides, status}`. Defaults come from backend startup configuration; effective values apply the stored workspace overrides on top of those defaults.
- `PATCH /api/settings` edits the workspace overrides. Omitted keys are unchanged, explicit `null` clears an override, and unknown fields are rejected. `DELETE /api/settings` clears all workspace overrides. Both return the same Settings shape as `GET`; neither changes `.env` or Session model overrides.

Editable fields are the three model IDs (`llm_model`, `sub_llm_model`, `decision_model`), `rlm_max_iters`, `rlm_max_llm_calls`, `rlm_max_depth`, `rlm_max_output_chars`, `history_max_turns`, `history_max_chars`, `daytona_target`, `daytona_auto_stop_minutes`, and `daytona_exec_timeout_seconds`. Infrastructure settings such as credentials, database URLs, gateway URL, Daytona Volume and snapshot, worker concurrency, MLflow configuration, and compiled artifact paths are not writable. `status` reports selected deployment metadata and credential-presence flags, not the credential values. See [Deployment Settings](features--deployment-settings) for defaults, validation ranges, and when changes take effect.

**Source:** `backend/src/fleet_rlm/api.py`, `backend/src/fleet_rlm/db.py`, `backend/src/fleet_rlm/interpreter.py`, and `frontend/src/lib/api.ts`.
