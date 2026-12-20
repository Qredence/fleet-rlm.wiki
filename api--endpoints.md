# Endpoint reference

This page documents payload shapes, query parameters, and status codes for the route groups. See [HTTP API](api) for the full route table and access rules, and [Streaming turns and replay](api--sse-streaming) for the two SSE endpoints.

## Sessions and workspace (`backend/src/fleet_rlm/http/workspace.py`)

| Endpoint | Request | Response |
| --- | --- | --- |
| `POST /api/sessions` | Optional JSON `{ "project_id": uuid }` | 201 `SessionView` (`id`, `title`, `project_id`, `model_override`, `reasoning_override`, `daytona_sandbox_id`, `deleting`, timestamps, `last_run_status`) |
| `GET /api/sessions` | Query `limit` 1–500 (default 100), `offset`, `project_id`, `standalone` (mutually exclusive with `project_id`) | List of `SessionView`, newest updated first |
| `GET /api/sessions/{id}` | — | `SessionView` |
| `PATCH /api/sessions/{id}` | JSON `SessionUpdate` fields: `title`, `model_override`, `reasoning_override` | `SessionView`; empty/no changes is rejected |
| `DELETE /api/sessions/{id}` | — | 204; marks session `deleting`, then removes sandbox, uploads, session objects, and row; provider failures return 503 and leave the session retryable |
| `GET /api/sessions/{id}/messages` | `limit` 1–50 (default none = full transcript; `before` alone defaults to 25), optional `before` root run UUID | Chronological message array; `Link: <...?limit=N&before=...>; rel="prev"` when older turns remain |
| `POST /api/sessions/{id}/files` | Multipart upload, one file, max 100 MiB body; filename must be a safe path component; `files/inline-message-*` reserved | 201 `FileView` with `path`, `sha256`, `size_bytes`, `id`, `version`; 409 if an upload or active turn is in progress |
| `GET /api/sessions/{id}/files` | — | Sorted manifest `FileView[]` |
| `GET /api/sessions/{id}/files/{file_path:path}` | — | File bytes as attachment; 404 for unknown or unreserved path |
| `GET /api/sessions/{id}/workspace` | — | Live sandbox `WorkspaceEntry[]` (browsable managed paths); returns empty if no sandbox |
| `GET /api/sessions/{id}/workspace/{file_path:path}` | — | Live sandbox file contents |
| `POST /api/sessions/{id}/skills` | JSON `{ path, sha256 }` where `path` starts with `artifacts/` and ends with `/SKILL.md` | 201 `SkillView`; 400 wrong path/kind, 409 digest mismatch or name conflict, 413 over 64 KiB, 422 invalid SKILL.md |

`GET /api/sessions/{id}/chat-model` and `GET /api/chat-model` return the effective chat model, submodel, decision model, and any session reasoning override without resolving provider secrets.

### Memories

| Endpoint | Request | Response |
| --- | --- | --- |
| `GET /api/memories` | Query filters: `approved`, `kind` (`fact`/`procedure`), `scope`, `project_id`, `session_id`, `memory_id`, `q`, `before_id`, `limit` (≤100) | `MemoryView[]` including origin, approval, scope, evaluation availability |
| `PATCH /api/memories/{id}` | `MemoryEdit`: `{content}` optional `approved`, `{approved}`, `{approved: true, procedure_scope}`, or `{use_proposal_from}` | Updated `MemoryView`; global procedure approval checks evaluation evidence |
| `DELETE /api/memories/{id}` | — | 204 |
| `POST /api/memories/{id}/evaluate` | `MemoryEvaluationArm` selection | 202 with evaluation job handle; only for covered web-research procedures |
| `POST /api/sessions/{id}/runs/{run_id}/refine` | — | `RefineTurnView` with a pending procedure memory drafted from the run |

### Skills

| Endpoint | Notes |
| --- | --- |
| `GET /api/skills?project_id=` | Registry filtered by project allowlist when provided; only available Skills |
| `GET /api/skills/{name}?project_id=` | `SkillDetail`; 404 when unavailable |
| `POST /api/sessions/{id}/skills` | Installs into Postgres (`installed_skills`) for standalone sessions or `project_skills` for project threads; rejects collisions with workspace or bundled names |

## Chat and traces (`backend/src/fleet_rlm/http/chat.py`)

| Endpoint | Request | Response |
| --- | --- | --- |
| `POST /api/sessions/{id}/chat` | `ChatPayload`: `messages` (latest user text required), `pinned_skills: string[]`, `selected_project_file_ids: uuid[]` (≤16) | `text/event-stream` with header `x-vercel-ai-ui-message-stream: v1`; AI SDK frames terminated by raw `[DONE]`. Errors before streaming: 422 for unknown/unavailable pins or non-project selection, 409 for a running root or active upload, 499 on disconnect during admission, 503 busy with `Retry-After: 1` |
| `GET /api/traces/{trace_id}/link` | `tr-<32 hex>` | `{url}` only when the trace is in this experiment; `{url: null}` otherwise |
| `GET /api/sessions/{id}/runs/{run_id}/trace` | `offset` (≥0) | `{spans, next_offset?}` redacted span evidence; validates trace run/session/kind tags before returning |

The chat endpoint's max body defaults to the app 1 MiB limit and can be raised with `FLEET_CHAT_MAX_BODY_BYTES`.

## Projects (`backend/src/fleet_rlm/http/projects.py`)

| Endpoint | Request | Response |
| --- | --- | --- |
| `POST /api/projects` | `{name}` | 201 `ProjectView` (`revision`, policy fields) |
| `GET /api/projects` | `limit` (1–100, default 20), `offset`, `archived` (default false) | `ProjectView[]` |
| `GET /api/projects/{id}` | — | `ProjectView`; 404 `Project not found` when unknown |
| `PATCH /api/projects/{id}` | `{expected_revision, name?, archive?}` | Updated `ProjectView`; archive is blocked while active roots, uploads, or staging receipts exist |
| `PUT /api/projects/{id}/policy` | `PolicyEdit`: `{expected_version, instructions, skill_allowlist, default_pins}` | Updated `ProjectView` |
| `GET /api/projects/{id}/files` | `revision` (optional), `offset`, `limit` (default 20, max 100), optional exact `path` for newest-first history | `{revision, files: Version[]}`; `Version` includes `freshness` |
| `POST /api/projects/{id}/files` | `catalog.Save`: `{request_id, path, expected_file_id, source}` where source is `{kind: "file", session_id, file_id, sha256, version}` or `{kind: "answer", session_id, run_id, sha256}`; path under `sources/`, `results/`, or `notes/`; max 256 MiB | 201 committed, 200 committed replay, 202 pending transfer with `Retry-After`, 410 abandoned request, 412 head conflict, 409 other conflicts |
| `GET /api/projects/{id}/files/{file_id}` | — | Verified bytes with integrity check |
| `GET /api/projects/{id}/search` | `q` (max 200 chars), `offset` (≥0) | Search leads at the pinned project revision |
| `GET /api/projects/{id}/skills` | — | `string[]` project-owned Skill names |
| `DELETE /api/projects/{id}/skills/{name}` | — | 204 after locking the active project; 409 if the Skill is referenced by project default pins or the allowlist; 404 if absent |

Project publication semantics and recovery are described in [Project workspaces](features--project-workspaces).

## Settings and model catalog (`backend/src/fleet_rlm/http/settings.py`)

| Endpoint | Request | Response |
| --- | --- | --- |
| `GET /api/models` | — | `ModelCatalog`: model lists per role, cached provider discovery, decision-model validity, `Cache-Control` handling |
| `GET /api/settings` | — | `WorkspaceSettingsView`: effective mutable overrides, gate calibration states (`verified`, `floating`, `mismatch`, `unknown`, `none`), decision provider |
| `PATCH /api/settings` | `WorkspaceSettingsPatch` with `extra="forbid"`: model names non-empty, `rlm_max_iters` 1–100, `rlm_max_llm_calls` 1–500, `rlm_max_depth` 1–7, `rlm_max_output_chars` 500–200000, `history_max_turns` 0–100, `history_max_chars` 1000–200000, `daytona_exec_timeout_seconds` 5–600 | Updated view; decision model must validate against effective provider |
| `DELETE /api/settings` | — | Resets overrides to environment defaults |

## Providers and ChatGPT plan (`backend/src/fleet_rlm/http/providers.py`)

Read endpoints require workspace access. Write endpoints (`POST`/`PATCH`/`DELETE`) require `require_provider_admin`:

- `GET /api/optimizations/providers` lists providers with models and active role bindings.
- `POST /api/optimizations/providers` registers `{name, dialect, base_url?, api_key?, models?, default_model?, ...}`; keys are encrypted on write.
- `PATCH /api/optimizations/providers/{id}`, `DELETE .../{id}`, `POST .../probe`, `POST .../{id}/models` refresh models.
- ChatGPT plan routes (`/api/chatgpt`, `/api/chatgpt/authorize`, `/api/chatgpt/profiles/{id}/select|models|sign-out`, `PATCH /api/chatgpt/defaults`) use the local service; `GET /api/chatgpt` returns `Cache-Control: no-store`. Callback routes are mounted on `callback_router` without the `/api` bearer dependency.

## Optimization (`backend/src/fleet_rlm/http/optimizations.py`)

| Endpoint | Request | Response |
| --- | --- | --- |
| `GET /api/optimizations/overview` | — | Targets, incumbents, active job, promotions, gate calibration, merged settings snapshot |
| `GET /api/optimizations/datasets` | — | Dataset summaries with row counts and labels |
| `POST /api/optimizations/datasets` | Multipart `POST` max body 10 MiB, one file | 201 dataset summary |
| `GET /api/optimizations/datasets/{id}/preview` | `limit` 1–50 (default 25) | Preview rows |
| `DELETE /api/optimizations/datasets/{id}` | — | 204 |
| `GET /api/optimizations/jobs` | `target`, `status` | `OptimizationJobSummary[]` |
| `POST /api/optimizations/jobs` | Job launch payload (target, dataset, options, roles) | 201 detail; 409 when the target already has an active job (partial unique index) |
| `GET /api/optimizations/jobs/{id}` | — | `OptimizationJobDetail` including progress, logs, artifacts |
| `GET /api/optimizations/jobs/{id}/events` | — | `text/event-stream` named `snapshot`/`update`/`done` events plus `: ping` comments |
| `POST /api/optimizations/jobs/{id}/cancel` | — | Detail with cancellation requested |
| `POST /api/optimizations/jobs/{id}/promote` | `PromoteJobRequest` | Promotion result; incumbent freshness checked in Postgres |
| `POST /api/optimizations/targets/{target}/rollback` | `RollbackTargetRequest` | Rollback result |

## Related pages

- [Streaming turns and replay](api--sse-streaming)
- [HTTP API](api)
- [Project workspaces](features--project-workspaces)
- [Optimization](systems--optimization)
- [Providers and models](features--providers-and-models)
- [Deployment settings](features--deployment-settings)
