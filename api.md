# Fleet-RLM API
Active contributors: Zachary BENSALEM


The fleet-rlm backend exposes one compact, Session-first HTTP API. It creates and manages Sessions, runs one fresh native `dspy.RLM` per Turn, streams Runtime Events over SSE, and serves durable Attachments, Artifacts, workspace files, and local settings policy. There is no `/api/v1`, no WebSocket execution surface, and no auth header: every request resolves to one deterministic process-local User and Workspace.

## Purpose

The API is the only public contract between the backend and the terminal client (`tools/fleet-tui/`). It is deliberately narrow. It exposes no optimization or evaluation API, no runtime-admin API, no caller-selected BYOK profile surface, and no public Artifact creation endpoint. `POST /api/artifacts` does not exist. The goal is a small, reviewable surface that the TypeScript client can implement fully and that the backend can keep type-safe.

## How it works

The backend is a FastAPI app assembled by `create_app()` in `src/fleet_rlm/api/app.py`. Routers in `src/fleet_rlm/api/routes/` are HTTP translators: they resolve runtime modules through dependencies in `src/fleet_rlm/api/dependencies.py` and never construct stores, engines, or provider clients directly. Lifespan composition installs one complete Daytona inventory through `src/fleet_rlm/composition/`, and private tests inject their own inventory.

Turn execution is the one streaming surface. `POST /api/sessions/{session_id}/turns` opens the AI SDK UI v1 SSE stream immediately and projects transport-neutral Runtime Events as typed chunks. The Event objects themselves are defined in `src/fleet_rlm/rlm/events.py` and covered on [Runtime Events](primitives--runtime-events); only `src/fleet_rlm/api/sse.py` owns their projection onto the wire.

## Endpoint groups

| Group | Base path | Purpose |
| --- | --- | --- |
| Sessions | `/api/sessions` | Session CRUD and ordered committed Turn history |
| Turns | `/api/sessions/{session_id}/turns` | Idempotent Turn execution over SSE |
| Attachments | `/api/attachments` | Durable Attachment upload and metadata lookup |
| Artifacts | `/api/artifacts` | Committed metadata and verified content download |
| Runs | `/api/runs/{run_id}/cancellation` | Durable Run cancellation |
| Skills | `/api/skills` | Bounded system Skill Card discovery |
| Volume | `/api/volume/tree` | Daytona-only read-only logical Volume path view |
| Workspace files | `/api/files` | Session Workspace `files/` list/read/write/append/delete/edit |
| Settings | `/api/settings` | Loopback-only read/edit of non-secret TOML policy |

See [REST endpoints](api--rest-endpoints) for the full method-and-path table.

## Base URL

Local development serves on `http://127.0.0.1:8000`. All public routes live under the `/api` prefix. Turn creation and settings edits require the process to be reachable locally: the settings surface rejects non-loopback clients even when the API has been explicitly bound to a network interface.

## How the generated contracts work

The runtime contract is derived from one source of truth. `src/fleet_rlm/api/ui_stream.py` owns the typed discriminated `FleetUIMessageChunk` union, and `src/fleet_rlm/api/openapi.py` installs an OpenAPI hook that inlines that schema plus the closed `ErrorResponse` shape. `make api-sync` then writes two checked artifacts:

- `openapi.yaml` at the repo root: the generated API document.
- `tools/fleet-tui/src/generated/openapi.ts`: generated TUI HTTP types.

The TUI also consumes generated chunk validation tables in `tools/fleet-tui/src/generated/fleet-ui-chunk-validation.ts`. Do not hand-edit any of these generated files; regenerate them with `make api-sync` after an HTTP contract change and run `make api-check` to verify. The authoritative human-readable reference is `docs/reference/http-api.md`.

## Integration points

- The terminal client is `tools/fleet-tui/`, which consumes the SSE stream through `tools/fleet-tui/src/fleet-turn-stream.ts` and the settings policy through `tools/fleet-tui/src/fleet-api-client.ts`.
- Persistence is SQLAlchemy behind Alembic; see [Persistence](systems--persistence).
- Turn execution and idempotency are owned by the chat pipeline; see [Turn pipeline](systems--turn-pipeline).
- Runtime policy resolution is described in [Reference configuration](systems--configuration) and the [settings surface](api--policy-and-settings).
- The backend service entry point is documented in [Backend service](applications--backend-service).

## Key source files

| File | Role |
| --- | --- |
| `src/fleet_rlm/api/app.py` | `create_app()` app factory and router installation |
| `src/fleet_rlm/api/routes/` | Router modules for each endpoint group |
| `src/fleet_rlm/api/dependencies.py` | Dependency aliases that resolve runtime modules |
| `src/fleet_rlm/api/schemas.py` | Pydantic request and response models |
| `src/fleet_rlm/api/sse.py` | Public AI SDK UI v1 SSE projection |
| `src/fleet_rlm/api/ui_stream.py` | Typed live transport chunk union |
| `src/fleet_rlm/api/openapi.py` | OpenAPI derivation from the chunk models |
| `openapi.yaml` | Generated OpenAPI document (checked artifact) |
