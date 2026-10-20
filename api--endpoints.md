# Endpoints

Active contributors: Zachary Bensalem

Every route below exists in `src/fleet_rlm/api/routes/` and appears in
`openapi.yaml`. Paths are absolute because routers are included without a
prefix.

## Health and system

| Method | Path | Purpose |
| --- | --- | --- |
| `GET` | `/health` | Return `status`, package `version`, and the initialized non-secret MLflow destination (`mode`, tracking URI, workspace host, experiment names, trace location, experiment ID, `ready`). |

`/health` reads `app.state` only and does not touch PostgreSQL or Daytona. It is
safe to poll before a client decides whether an existing server can be reused.
Reuse fails when the destination does not match the client's configuration.

## Sessions and configuration

| Method | Path | Purpose |
| --- | --- | --- |
| `GET` | `/sessions` | List the 100 most recently updated Sessions with `updated_at` and `turn_count`. |
| `DELETE` | `/sessions/{session_id}` | Evict this process's runtime: stop the sandbox, release the lease, keep stored history. |
| `GET` | `/sessions/{session_id}/config` | Return mode, root/sub model IDs, selected context descriptor, effective non-secret configuration with provenance and digest, and limits. |
| `PUT` | `/sessions/{session_id}/model` | Validate and bind an accessible model to the `root` or `sub` role, persist it, and rebuild the engine. |
| `GET` | `/sessions/{session_id}/mode` | Return the Session's execution mode. |
| `PUT` | `/sessions/{session_id}/mode` | Persist and apply `rlm`, `flex`, or `hybrid`; the current context descriptor is saved with the mode. |
| `GET` | `/sessions/{session_id}/history` | Return committed Turn history from PostgreSQL without taking the runtime lease. |
| `GET` | `/sessions/{session_id}/turns/{turn_id}` | Return one durable Turn status, or 404 when unknown. Available while another worker owns the Session. |
| `PUT` | `/sessions/{session_id}/context` | Select a workspace file as the Session's dataset context and persist its size and SHA-256. |
| `DELETE` | `/sessions/{session_id}/context` | Clear the selected context and persist the change. |

Notes:

- `DELETE /sessions/{session_id}` answers 404 when this process holds no runtime
  for the Session, and 409 when a Turn is still running (registry eviction has
  its own bounded wait).
- `/config` never includes credentials. `configuration.values` is dumped with
  secret fields excluded, and `sources` records where each value came from
  (`default`, `toml`, `dotenv`, `environment`, `explicit`, `session`).
- Model selection body: `{"role": "root"|"sub", "model": "openai/<catalog>.<schema>.<service>"}`.
  The `role` defaults to `root`. The model string is validated against a pattern
  before discovery. An inaccessible or non-chat service is 422; a busy Turn is
  409; discovery or persistence failure is a sanitized 503 with the current
  engine left in place. Accessible metadata does not prove inference readiness.
- Context selection body: `{"path": "...", "description": "..."}`. The file must
  resolve inside the Session workspace and the response reports its digest.
- Mode and model overrides survive restarts because they are stored in runtime
  settings; operator-owned secrets and resource limits are not writable through
  these endpoints.

## Models

| Method | Path | Purpose |
| --- | --- | --- |
| `GET` | `/models?scope=system.ai` | Discover authorized chat-capable Unity Gateway model services (up to 1000) in a catalog/schema scope. |

An invalid scope or missing Gateway credentials returns 422 with a fixed
message; a discovery failure returns a sanitized 503. The default scope is
`system.ai`.

## Workspace

| Method | Path | Purpose |
| --- | --- | --- |
| `GET` | `/sessions/{session_id}/files` | List workspace files and the `artifacts/` subset. Does not download contents. |
| `GET` | `/sessions/{session_id}/workspace/tree` | Same listing as `/files`, exposed under the workspace path. |
| `GET` | `/sessions/{session_id}/workspace/stat/{rel_path}` | Return one file's `size_bytes` and SHA-256. |
| `GET` | `/sessions/{session_id}/workspace/files/{rel_path}` | Download one file as an attachment, capped at 25 MB. |
| `PUT` | `/sessions/{session_id}/workspace/files/{rel_path}` | Write one file from UTF-8 text or base64, capped at 25 MB. |
| `DELETE` | `/sessions/{session_id}/workspace/files/{rel_path}` | Delete one workspace file. |
| `POST` | `/sessions/{session_id}/attach` | Store a multipart upload under `files/`. |

Notes:

- `rel_path` uses the `:path` converter, so nested paths such as
  `artifacts/report.md` are accepted. Validation and symlink rejection happen in
  the sandbox manager and `src/fleet_rlm/workspace.py`; violations are 404 for
  reads, stat, and delete.
- Writes must supply exactly one of `content` (UTF-8 text) or `content_base64`.
  Supplying both or neither is 422. A decoded body over 25 MB is 413.
- `attach` takes a `multipart/form-data` body with a `file` field. The filename
  is reduced to its basename; empty names, `.`, `..`, and NUL bytes are 422. The
  effective limit is `min(FLEET_MAX_UPLOAD_BYTES, 25 MB)`, and an oversized
  upload is 413. The response contains `mounted_path` (for example
  `/workspace/files/input.csv`) and `rel_path` (`files/input.csv`).
- Download and write handlers stage bytes in temporary files and clean them up
  on success and failure.

## Turns

| Method | Path | Purpose |
| --- | --- | --- |
| `POST` | `/sessions/{session_id}/turn` | Run one Turn and stream activity as `text/event-stream`. |

Body:

```json
{"task": "Summarize the attached CSV.", "idempotency_key": "ledger-review-1", "record_replay": false}
```

- `task` is required, non-empty, and length-capped.
- `idempotency_key` is optional and capped at 128 characters. Intent is
  persisted before execution. A completed key replays the recorded outcome
  without re-running; a failed or uncertain outcome returns an `error` event and
  does not replay side effects. Replayed outcomes carry the original `turn_id`.
- `record_replay` defaults to `false`. When true, Fleet captures a bounded
  snapshot of the conversation, memories, dataset handle, Skill catalog,
  non-secret runtime configuration, and workspace bytes (up to 8 MB) after a
  successful Turn. Snapshot retention is opt-in because it can retain sensitive
  workspace content.

The handler waits for the Session lock asynchronously, so a long-running Turn
does not pin a threadpool worker while a stream request is queued. See
[SSE streaming](api--sse-streaming) for event shapes and cancellation.

## Memory

| Method | Path | Purpose |
| --- | --- | --- |
| `GET` | `/sessions/{session_id}/memory?q=...` | List the Session's memory entries, optionally filtered by a text query. |
| `PUT` | `/sessions/{session_id}/memory/{memory_id}` | Save one entry: `content`, `kind`, `sources`, `reviewed`. |
| `DELETE` | `/sessions/{session_id}/memory/{memory_id}` | Delete one entry. |

Body for `PUT`:

```json
{"content": "Totals must be verified with Python.", "kind": "procedure", "sources": {"files/ledger.csv": "sha256:..."}, "reviewed": true}
```

`content` is 1 to 10,000 characters. `kind` must be one of `observation`,
`preference`, `hypothesis`, or `procedure` and defaults to `observation`.
`sources` maps paths to digests, at most 100 entries. `reviewed` defaults to
false; only reviewed entries are included as Turn evidence.

## Skills

| Method | Path | Purpose |
| --- | --- | --- |
| `GET` | `/skills?session_id=default` | Sync local Skills to the Session volume and return the catalog XML. |
| `POST` | `/skills/pull?session_id=default` | Export the Session volume's Skills to the configured local user Skill directory. |
| `POST` | `/skills/push?session_id=default` | Synchronize validated local user Skills to the Session volume and return the count. |

All three accept an optional `session_id` query parameter defaulting to
`default`. Local user Skills are read from `.fleet/skills/`; `.agents/skills/` is
developer guidance and is never synchronized as user Skills. These routes take
the Session lock.

## Error codes

| Status | When |
| --- | --- |
| `404` | Unknown Turn, unknown workspace path, or eviction requested for a Session with no runtime in this process. |
| `409` | A Turn or workspace change holds the Session lock after a two-second wait. |
| `413` | Workspace write or attachment exceeds 25 MB (or the configured upload limit). |
| `422` | Invalid Session ID, invalid request body, invalid path, inaccessible model, or invalid discovery scope. |
| `503` | Store or registry not ready, sandbox/runtime unavailable, model discovery failure, or a sanitized internal failure. |

Unexpected failures are logged by exception type only. The response detail is
the route's fixed message, not provider or database text.

## Key source files

| File | Role |
| --- | --- |
| `src/fleet_rlm/api/routes/sessions.py` | Sessions, models, mode, history, Turn status, context, memory, Skills |
| `src/fleet_rlm/api/routes/workspace.py` | Workspace listing, stat, read, write, delete, attach |
| `src/fleet_rlm/api/routes/turns.py` | Turn stream handler and lock acquisition |
| `src/fleet_rlm/api/schemas.py` | Body and response models, field limits and patterns |
| `src/fleet_rlm/api/deps.py` | 422/404/503 translation and the 409 lock |
| `src/fleet_rlm/config.py` | `FLEET_MAX_UPLOAD_BYTES` and other settings |
| `openapi.yaml` | Generated contract for all routes |
| `docs/reference/http-api.md` | Route reference and payload notes |

## Related

- [HTTP API](api)
- [SSE streaming](api--sse-streaming)
- [Workspace and file handling](features--workspace-file-handling)
- [Configuration reference](reference--configuration)
- [Session lifecycle](systems--session-and-workspace--session-lifecycle)
- [Security](security)
