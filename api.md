# HTTP API

Fleet RLM exposes one FastAPI HTTP surface, served on local port 8000 by `fleet web` or `fleet-rlm serve-api`. `src/fleet_rlm/app.py` `create_app()` installs nine routers, all thin HTTP translators that retrieve runtime modules through dependency aliases in `src/fleet_rlm/api/dependencies.py`. There is no `/api/v1`, no WebSocket, and no legacy chat surface.

## Scope model

The API is single-user by construction. `src/fleet_rlm/api/local_scope.py` defines one deterministic process-local `LocalScope` with a fixed user id (`uuid5(NAMESPACE_URL, "fleet-rlm/local-user")`) and workspace id. Every scoped route resolves that scope through the `LocalScopeDep` dependency; the API accepts no `Authorization` header and no caller-supplied identity headers. Credentials stay in the BYOK profile policy, never in requests (see [BYOK](features--byok)).

The `/api/settings` routes are a separate administration surface: `require_loopback_client` in `src/fleet_rlm/api/dependencies.py` rejects any request with proxy-forwarding headers (`x-forwarded-for`, `forwarded`, `x-real-ip`) or a non-loopback client address, even if the API was bound to a network interface.

## Contract sources

The machine-readable contract is `openapi.yaml`, generated from the running app by `make api-sync` together with `tools/fleet-tui/src/generated/openapi.ts`; neither may be hand-edited, and `make api-check` enforces sync. `docs/reference/http-api.md` is the human-readable summary. The request/response Pydantic models live in `src/fleet_rlm/api/schemas.py`, and the typed live SSE chunk union lives in `src/fleet_rlm/api/ui_stream.py`.

## Route groups

| Group | Router file | Prefix | Purpose |
| --- | --- | --- | --- |
| Turns | `src/fleet_rlm/api/routes/turns.py` | `/api/sessions` | Idempotent Turn creation with SSE streaming |
| Sessions | `src/fleet_rlm/api/routes/sessions.py` | `/api/sessions` | Session CRUD and committed Turn history |
| Attachments | `src/fleet_rlm/api/routes/attachments.py` | `/api/attachments` | Durable upload and metadata lookup |
| Artifacts | `src/fleet_rlm/api/routes/artifacts.py` | `/api/artifacts` | Committed Artifact metadata and bytes |
| Runs | `src/fleet_rlm/api/routes/runs.py` | `/api/runs` | Durable Run cancellation |
| Skills | `src/fleet_rlm/api/routes/skills.py` | `/api/skills` | Bundled Skill Card discovery |
| Settings | `src/fleet_rlm/api/routes/settings.py` | `/api/settings` | Loopback-only non-secret policy editor |
| Workspace files | `src/fleet_rlm/api/routes/workspace_files.py` | `/api/files` | Public `files/` namespace operations |
| Volume | `src/fleet_rlm/api/routes/volume.py` | `/api/volume` | Read-only logical volume tree |

## Pages in this section

| Page | Contents |
| --- | --- |
| [REST endpoints](api--rest-endpoints) | Full endpoint inventory, request/response schemas, and error codes |
| [SSE stream](api--sse-stream) | The AI SDK UI v1 live stream contract for Turn execution |
| [Policy and settings](api--policy-and-settings) | `/api/settings` policy editing, Skills discovery, and the volume tree |

For the runtime modules behind the routes, see [Backend service](applications--backend-service) and [Turn execution](features--turn-execution).
