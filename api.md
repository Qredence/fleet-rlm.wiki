# API
Active contributors: Zachary BENSALEM

Fleet RLM exposes a local, session-oriented FastAPI API. The normal product
client is `tools/fleet-tui/`, which creates Sessions, submits Turns, consumes
AI SDK UI v1 Server-Sent Events (SSE), and reloads committed history. The API
does not expose a legacy chat endpoint, WebSocket transport, bearer
authentication, or a public Workspace selector.

## Boundary map

```mermaid
graph LR
    C["pi-tui or HTTP client"] --> S["FastAPI routes"]
    S --> D["dependency aliases"]
    D --> I["RuntimeInventory"]
    I --> T["TurnCoordinator"]
    I --> P["catalogs and storage"]
    T --> E["Runtime Events"]
    E --> U["AI SDK UI v1 chunks"]
    U --> C
    T --> DB["committed Session history"]
    C -->|GET history| DB
```

Routes translate HTTP values only. They retrieve composed services through
`src/fleet_rlm/api/dependencies.py`; route handlers do not construct engines,
repositories, models, provider clients, Sandboxes, or interpreters. FastAPI
lifespan installs the complete inventory and gates routes while composition is
not ready.

## Local deterministic scope

Every request resolves to one process-local `LocalScope`:

- one stable internal User UUID;
- one stable internal Workspace UUID; and
- the same Session, Run, Attachment, Artifact, `files/`, and Volume namespace
  for the life of the process.

There is no `Authorization` contract and no caller-selected identity. Legacy or
synthetic `X-Fleet-User-Id` and `X-Fleet-Workspace-Id` headers do not change the
scope. This is a local BYOK boundary, not multi-tenant authentication.
`/api/settings` is stricter: it is loopback-only and rejects proxy-forwarding
headers even when the server is bound to a non-loopback interface.

## Public surfaces

| Area | Routes | Contract |
| --- | --- | --- |
| Sessions and Turns | `/api/sessions` | CRUD, committed history, and Turn SSE |
| Runs | `/api/runs/{run_id}/cancellation` | Owned cancellation intent |
| Attachments and Artifacts | `/api/attachments`, `/api/artifacts` | Durable metadata, verified downloads |
| Workspace files | `/api/files` | Bounded `files/` root reads and safe mutations |
| Volume view | `/api/volume/tree` | Bounded read-only logical tree |
| Skills | `/api/skills` | Bundled Skill Card metadata |
| Policy | `/api/settings` | Loopback, revision-checked TOML editing |

The [REST endpoint reference](api--rest-endpoints) lists request and failure
behavior. The [SSE reference](api--sse-stream) describes chunk types and
terminal ordering. For the user-visible lifecycle, see
[Turn execution](features--turn-execution) and
[native streaming](features--native-streaming).

## Source map

| Responsibility | Full repository-root path |
| --- | --- |
| Application factory and router installation | `src/fleet_rlm/app.py` |
| Dependency aliases, readiness, loopback guard | `src/fleet_rlm/api/dependencies.py` |
| Local scope | `src/fleet_rlm/api/local_scope.py` |
| HTTP schemas | `src/fleet_rlm/api/schemas.py` |
| Route modules | `src/fleet_rlm/api/routes/` |
| Runtime Event projection | `src/fleet_rlm/api/sse.py` |
| Typed UI chunks | `src/fleet_rlm/api/ui_stream.py` |
| Generated HTTP contract | `openapi.yaml` |

Contract coverage lives under
`tests/contracts/backend/`.
`make api-sync` owns generated OpenAPI and TUI types; neither generated file
should be edited by hand.
