# Applications
Active contributors: Zachary BENSALEM


Fleet RLM ships three applications: the FastAPI backend service, the `fleet` CLI launcher, and the pi-tui terminal client. This index summarizes each one and how they run together; each application has its own page with the detail.

## Purpose

The backend is the single deployment unit and the only place the RLM runtime exists. The CLI starts the backend, waits for readiness, launches the terminal client, and shuts both down. The client is a pure consumer of the HTTP/SSE contract: it owns no model, provider key, or sandbox.

## The three applications

| Application | Code | What it is |
| --- | --- | --- |
| Backend service | `src/fleet_rlm/` | FastAPI service that runs one fresh native `dspy.RLM` per Turn in a Daytona sandbox and streams the run over SSE. |
| Fleet CLI | `src/fleet_rlm/cli/` | Launcher that supervises the backend plus the TUI, owns the loopback bind safety check, and dispatches the Daytona doctor probe. |
| fleet-tui | `tools/fleet-tui/` | The only maintained client: a TypeScript pi-tui terminal that renders the backend's AI SDK UI v1 SSE contract as an operator timeline. |

## How they fit together

```mermaid
flowchart TD
    CLI[uv run fleet cli<br/>src/fleet_rlm/cli] --> BACKEND[FastAPI backend<br/>src/fleet_rlm]
    CLI --> TUI[pi-tui client<br/>tools/fleet-tui]
    TUI -->|HTTP + SSE<br/>POST /api/sessions/{id}/turns| BACKEND
    BACKEND --> DAYTONA[Daytona sandboxes + volumes]
    BACKEND --> PERSIST[SQLAlchemy + Alembic]
```

The backend installs one complete runtime inventory at lifespan startup and projects live runtime events onto the public AI SDK UI v1 stream. The CLI verifies prerequisites and database readiness before it spawns anything. The TUI opens a Session, submits Turns with an idempotency key, and projects the stream into a renderer-neutral store.

## Page links

- [Backend service](applications--backend-service): app factory, lifespan composition, routes, SSE projection, cloud deploy
- [Fleet CLI](applications--fleet-cli): supervision, readiness, bind safety, doctor probe
- [fleet-tui](fleet-tui/index.md): client entry points, layout, key abstractions
- [fleet-tui SSE pipeline](fleet-tui/sse-pipeline.md): stream lifecycle, validation, projection, hydration
- [fleet-tui rendering](fleet-tui/rendering.md): main-screen lifecycle, layout, themes, keybindings
- [fleet-tui commands](fleet-tui/commands.md): slash commands, TOML policy editing, artifact download

## Related pages

- [Architecture](overview--architecture): system components and the Turn data flow
- [Patterns and conventions](how-to-contribute--patterns-and-conventions): cross-cutting code rules
