# HTTP API

The FastAPI backend in `backend/src/fleet_rlm/api.py` mounts every product route under `/api` behind a shared authentication dependency. Health probes sit at the root. This page gives the route surface at a glance; full request and response details are in [Endpoint reference](api--endpoints) and stream protocols are in [Streaming turns and replay](api--sse-streaming).

## Authentication and access

`backend/src/fleet_rlm/http/dependencies.py` implements a `_WorkspaceAccess` ASGI middleware and a `require_auth` dependency:

- **Local loopback, no tokens configured.** Requests from the loopback address pass without a bearer token (`access = "local"`). This is the default single-user development mode.
- **Workspace token.** When `FLEET_API_BEARER_TOKEN` is set, clients send `Authorization: Bearer <token>`. Direct loopback requests still count as local unless a token is configured for provider admin.
- **Provider admin token.** Provider administration routes add `require_provider_admin`, which requires `FLEET_PROVIDER_ADMIN_TOKEN` (or the local mode only when no admin token is configured). Shared deployments must set distinct workspace and admin tokens and enable `FLEET_SHARED_DEPLOYMENT=true`.

Health probes (`/healthz`, `/readyz`) and the ChatGPT OAuth callback router are outside the `/api` bearer dependency. `readyz` checks that Daytona and Postgres are reachable.

## Route groups

| Prefix | Owner module | Purpose |
| --- | --- | --- |
| `/api/sessions`, `/api/memories`, `/api/skills` | `backend/src/fleet_rlm/http/workspace.py` | Sessions, chat model preview, messages, file upload/browse/download, memories, refine, Skill listing and installation |
| `/api/sessions/{id}/chat`, `/api/traces/{trace}/link`, `/api/sessions/{id}/runs/{run}/trace` | `backend/src/fleet_rlm/http/chat.py` | Streaming chat turn and trace evidence |
| `/api/projects` | `backend/src/fleet_rlm/http/projects.py` | Project CRUD, policy, versioned files, search, project Skills |
| `/api/models`, `/api/settings` | `backend/src/fleet_rlm/http/settings.py` | Model catalog, workspace settings and gate calibration status |
| `/api/chatgpt`, `/api/optimizations/providers` | `backend/src/fleet_rlm/http/providers.py` | Local ChatGPT plan and encrypted provider registry |
| `/api/optimizations` | `backend/src/fleet_rlm/http/optimizations.py` | Overview, datasets, jobs, events stream, promote, rollback |

## Routes in one table

| Method | Path | Notes |
| --- | --- | --- |
| GET | `/healthz` | Unauthenticated liveness `{"status": "ok"}` |
| GET | `/readyz` | Unauthenticated readiness (Daytona + `SELECT 1`) |
| POST/GET | `/api/sessions` | Create standalone or project session; list with filters |
| GET/PATCH/DELETE | `/api/sessions/{session_id}` | View, edit title/model override, delete (marks deleting, 204) |
| GET | `/api/sessions/{session_id}/chat-model` | Preview effective chat model and reasoning override |
| GET | `/api/chat-model` | Preview model for a new session |
| GET | `/api/sessions/{session_id}/messages` | Chronological transcript; `limit`/`before` paging with `Link` header |
| POST | `/api/sessions/{session_id}/files` | Upload input file up to 100 MiB |
| GET | `/api/sessions/{session_id}/files` | List manifest files |
| GET | `/api/sessions/{session_id}/files/{file_path:path}` | Download input or artifact |
| GET | `/api/sessions/{session_id}/workspace` | Browse live sandbox workspace entries |
| GET | `/api/sessions/{session_id}/workspace/{file_path:path}` | Read a sandbox workspace file |
| POST | `/api/sessions/{session_id}/chat` | Stream a turn (SSE, AI SDK frames, `[DONE]`) |
| GET | `/api/traces/{trace_id}/link` | Resolve MLflow trace URL when it belongs to this experiment |
| GET | `/api/sessions/{session_id}/runs/{run_id}/trace` | Paged redacted historical trace spans |
| GET | `/api/memories` | List memories with filters |
| PATCH/DELETE | `/api/memories/{memory_id}` | Approve, edit, set procedure scope, or delete |
| POST | `/api/memories/{memory_id}/evaluate` | Start report-only memory evaluation (202) |
| POST | `/api/sessions/{session_id}/runs/{run_id}/refine` | Draft a procedure memory from a completed run |
| GET | `/api/skills`, `/api/skills/{name}` | List or detail available Skills (optional `project_id`) |
| POST | `/api/sessions/{session_id}/skills` | Install a generated `artifacts/.../SKILL.md` artifact |
| POST/GET | `/api/projects` | Create/list projects |
| GET/PATCH | `/api/projects/{project_id}` | View, rename, archive with `expected_revision` |
| PUT | `/api/projects/{project_id}/policy` | Update instructions, skill allowlist, default pins |
| GET/POST | `/api/projects/{project_id}/files` | List versioned heads (paged, `revision`); save a new version |
| GET | `/api/projects/{project_id}/files/{file_id}` | Download verified project bytes |
| GET | `/api/projects/{project_id}/search` | Search file heads, approved knowledge, sibling conversation excerpts |
| GET/DELETE | `/api/projects/{project_id}/skills[/{name}]` | List or remove project-owned Skills |
| GET | `/api/models` | Model catalog for primary/sub/decision roles |
| GET/PATCH/DELETE | `/api/settings` | Workspace settings view, overrides, reset |
| GET/POST/PATCH/DELETE | `/api/chatgpt` | Local ChatGPT plan status, authorize, select profile, models, sign-out, defaults |
| GET/POST/PATCH/DELETE | `/api/optimizations/providers` | Provider registry (admin token for writes) |
| POST | `/api/optimizations/providers/probe` | Probe an endpoint before saving (admin) |
| POST | `/api/optimizations/providers/{provider_id}/models` | Refresh provider models (admin) |
| GET | `/api/optimizations/overview` | Targets, active jobs, promotions, gate state |
| GET/POST/DELETE | `/api/optimizations/datasets` | List, upload, delete datasets |
| GET | `/api/optimizations/datasets/{dataset_id}/preview` | Preview dataset rows |
| GET/POST | `/api/optimizations/jobs` | List jobs; create a job (409 when target has an active job) |
| GET | `/api/optimizations/jobs/{job_id}` | Job detail |
| GET | `/api/optimizations/jobs/{job_id}/events` | SSE named events: `snapshot`, `update`, `done`, pings |
| POST | `/api/optimizations/jobs/{job_id}/cancel` | Request cancellation |
| POST | `/api/optimizations/jobs/{job_id}/promote` | Promote qualified job |
| POST | `/api/optimizations/targets/{target}/rollback` | Roll back a target to a prior promotion |

## Request validation and errors

`backend/src/fleet_rlm/api.py` registers exception handlers that map domain errors to HTTP statuses:

- Validation errors return `422` with reduced details (extra fields are surfaced as type errors; internal messages are collapsed to `Invalid value`).
- `ProjectError` carries its own status (409/410/412/503 for publication flows).
- `SessionNotFoundError` → 404; `TurnConflictError` → 409; admission timeout → 503 with `Retry-After`.
- `DaytonaError` → 502; `StorageError` → 503; missing storage objects → 404; `SandboxStartupError` → 503 with operator help text.
- `PlanError` (ChatGPT plan) → 409 with `Cache-Control: no-store`.

## Related pages

- [Endpoint reference](api--endpoints)
- [Streaming turns and replay](api--sse-streaming)
- [Security](security)
- [Persistence](systems--persistence)
- [Browser client](systems--web-client)
