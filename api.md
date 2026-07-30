# API

Fleet RLM exposes one HTTP and SSE surface from the FastAPI backend in `src/fleet_rlm/api/`: per-session Turn streaming, session and history CRUD, attachment and artifact access, skill discovery, run cancellation, loopback-only settings, and workspace file operations. Everything runs under one deterministic process-local user and workspace scope with no Authorization header.

## Route groups

| Group | Router | Base path | Purpose |
| --- | --- | --- | --- |
| Turns | `api/routes/turns.py` | `/api/sessions/{session_id}/turns` | Create a Turn; SSE stream of AI SDK UI v1 chunks |
| Sessions | `api/routes/sessions.py` | `/api/sessions` | Create, list, read, patch sessions; paged turn history |
| Attachments | `api/routes/attachments.py` | `/api/attachments` | Upload and read authorized attachment metadata |
| Artifacts | `api/routes/artifacts.py` | `/api/artifacts` | Read committed artifact metadata and content |
| Skills | `api/routes/skills.py` | `/api/skills` | Bounded bundled Skill card discovery |
| Runs | `api/routes/runs.py` | `/api/runs` | Durable idempotent run cancellation |
| Settings | `api/routes/settings.py` | `/api/settings` | Loopback-only editor for the committed TOML policy |
| Workspace files | `api/routes/workspace_files.py` | `/api/files` | List, stat, paged read, write, append under the public `files/` root |
| Volume | `api/routes/volume.py` | `/api/volume` | Read-only logical tree of the workspace volume |

Routes are HTTP translators only. They resolve runtime modules through the dependency aliases in `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/api/dependencies.py` and never construct stores, engines, LMs, or provider clients themselves. `create_app()` installs routers, error handlers, the OpenAPI hook, and the static in-memory bundled Skill catalog; lifespan composition installs one complete Deno, Daytona, or private-test inventory.

## Local scope auth model

`/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/api/local_scope.py` defines `LocalScope`: a stable pair of UUIDv5 IDs derived from fixed namespace URLs (`fleet-rlm/local-user`, `fleet-rlm/local-workspace`). Every request resolves this one process-local user and workspace through `get_local_scope`; there is no Authorization header and no synthetic identity header. This fits the single-user BYOK model where provider secrets come from the selected TOML profile and never through API requests. The settings routes add `require_loopback_client`, which rejects proxied requests (`x-forwarded-for` or `forwarded` headers) and non-loopback client addresses so filesystem policy administration stays local even on an unsafe bind.

## Intentionally absent

The API deliberately has no:

- `/api/v1` route prefix or legacy top-level chat endpoints (removed at cutover)
- WebSocket execution channel; the single streaming path is SSE
- Volume browser with mutation; `/api/volume/tree` is read-only and file mutation goes through `/api/files`
- Public artifact creation; artifacts are written only inside the successful Turn commit by `TurnLifecycle.finish()`
- Auth, environment alias, or compatibility endpoints

## Errors and schemas

All error responses use the closed `ErrorResponse {code, message}` shape from `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/api/errors.py`; request-validation failures collapse to `invalid_request` and never leak field details, and turn-preparation failures surface sanitized diagnostics (`normalize_turn_failure`) with correlation headers. Public request and response models live in `api/schemas.py`.

## OpenAPI generation

`/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/api/openapi.py` installs one deterministic schema hook shared by runtime docs and contract generation. It swaps every 4xx/5xx response to the `ErrorResponse` component and attaches a `FleetUIMessageChunk` `oneOf` union (built from the chunk vocabulary in `api/sse.py`) to the Turn endpoint's event stream. `make api-sync` regenerates `openapi.yaml` and `tools/fleet-tui/src/generated/openapi.ts` from this hook; never hand-edit either artifact, and run `make api-check` after any HTTP contract change.

## Key source files

- `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/api/dependencies.py`
- `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/api/local_scope.py`
- `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/api/errors.py`
- `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/api/openapi.py`
- `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/api/schemas.py`

## See also

- [REST endpoints](api--rest-endpoints)
- [SSE stream](api--sse-stream)
- [Architecture](overview--architecture)
