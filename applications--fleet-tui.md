# Fleet TUI

Fleet TUI (`@qredence/fleet-tui`, private) is the maintained terminal client for fleet-rlm: a TypeScript ESM Node application under `tools/fleet-tui/` built on `@earendil-works/pi-tui` 0.82.0. It owns no model, provider key, or Sandbox; it consumes the HTTP and SSE contract of the [backend service](applications--backend-service) and renders a monochrome operator timeline in native terminal scrollback, with no mouse capture and no transcript viewport.

## Purpose

The client connects to a running Fleet API (default `http://127.0.0.1:8000`, overridable with `--api-url` or `FLEET_API_URL`), creates or resumes a Session, submits Turn prompts, streams the resulting chunks over SSE, and projects them into a store-rendered timeline. The same store also renders durable history reloaded on resume, so a live Turn and a replayed Turn look identical.

## Directory layout

| Path | Role |
| --- | --- |
| `tools/fleet-tui/src/cli.ts` | Executable entry point, TTY checks, session create/resume |
| `tools/fleet-tui/src/cli-core.ts` | `parseArgs`, `createFleetClient`, artifact download with integrity checks |
| `tools/fleet-tui/src/fleet-api-client.ts` | `FleetApiClient` REST and SSE transport, `FleetApiError` |
| `tools/fleet-tui/src/fleet-turn-stream.ts` | `streamFleetTurn` strict-ordering stream generator |
| `tools/fleet-tui/src/sse.ts` | `parseSSE` frame splitter, `parseUIChunk` type guard |
| `tools/fleet-tui/src/generated/openapi.ts` | Generated contract types (`make api-sync`); never hand-edited |
| `tools/fleet-tui/src/tui/` | Store, projection, runner, screen, renderer, commands, theme |
| `tools/fleet-tui/src/tests/`, `tools/fleet-tui/src/tui/tests/` | 18 Vitest suites beside their source level |

## Key abstractions

| Abstraction | File | Responsibility |
| --- | --- | --- |
| `FleetApiClient` | `tools/fleet-tui/src/fleet-api-client.ts` | Typed REST calls plus SSE turn stream open; validates the `x-vercel-ai-ui-message-stream: v1` header |
| `FleetApiError` | `tools/fleet-tui/src/fleet-api-client.ts` | Error with `status`, `correlationId` (from `x-request-id`), and `code`; status 0 means unreachable API |
| `streamFleetTurn` | `tools/fleet-tui/src/fleet-turn-stream.ts` | Async generator that enforces stream lifecycle invariants |
| `ConversationStore` | `tools/fleet-tui/src/tui/store.ts` | Renderer-independent source of truth; all state changes go through `dispatch` and the pure `reduce` |
| `LiveTurnProjector` | `tools/fleet-tui/src/tui/projection.ts` | Converts live chunks into store events; `projectDurableTurns` does the same for durable history |
| `RunController` | `tools/fleet-tui/src/tui/runner.ts` | Owns the in-flight Turn: submit, stream loop, cancel, error policy |
| `FleetTuiApplication` | `tools/fleet-tui/src/tui/application.ts` | Wires pi-tui `TUI`, `Editor`, keybindings, screen, and the run controller |
| `FleetScreen` | `tools/fleet-tui/src/tui/screen.ts` | Layout: transcript, activity loader, editor, footer |

## How it works

The entry point `run()` in `tools/fleet-tui/src/cli.ts` first tries a one-shot artifact download (`artifact <uuid> --output <path>`), then requires interactive stdin and stdout TTYs. It creates or resumes a Session, projects durable turns with `projectDurableTurns`, prints the session id, and starts the pi-tui application.

```mermaid
flowchart LR
    cli["cli.ts run()"] --> client["FleetApiClient"]
    cli --> app["createFleetTui (application.ts)"]
    app --> store["ConversationStore"]
    app --> runner["RunController"]
    runner --> stream["streamFleetTurn"]
    stream --> sse["parseSSE / parseUIChunk"]
    sse --> client
    stream --> proj["LiveTurnProjector"]
    proj --> store
    store --> screen["FleetScreen / TranscriptComponent"]
    screen --> renderer["message-renderer.ts + theme.ts"]
```

Every state mutation flows through `store.dispatch`; subscribers repaint the screen. During a Turn, `RunController` feeds each validated chunk into `LiveTurnProjector.push()`, which returns store events that are dispatched in order.

## Integration points

- Backend HTTP/SSE contract: [sse-pipeline.md](applications--fleet-tui--sse-pipeline) and [../../api/sse-stream.md](api--sse-stream).
- Generated types come from the root OpenAPI document via `make api-sync`; regenerate rather than editing `tools/fleet-tui/src/generated/openapi.ts`.
- Runtime requirements: Node 22.19.0 or newer and pnpm. Scripts: `pnpm start` (tsx), `pnpm test`, `pnpm typecheck`, `pnpm lint`, plus the composite `make tui-check` lane.

## Entry points for modification

- New slash command: register in `tools/fleet-tui/src/tui/commands.ts`, add overlay support in `command-presenter.ts` if interactive. See [commands.md](applications--fleet-tui--commands).
- New chunk variant: extend the backend contract, rerun `make api-sync`, then update `sse.ts` guards, `projection.ts`, and `message-renderer.ts`.
- New evidence rendering: extend `renderMessage` in `tools/fleet-tui/src/tui/message-renderer.ts` and the `Message` type in `store.ts`. See [rendering.md](applications--fleet-tui--rendering).

## Pages

- [SSE pipeline](applications--fleet-tui--sse-pipeline), transport, frame parsing, stream invariants
- [Rendering](applications--fleet-tui--rendering), store, projection, screen, transcript, theme
- [Commands](applications--fleet-tui--commands), slash commands, presenters, autocomplete, artifact download

## Related pages

- [Architecture](overview--architecture)
- [Getting started](overview--getting-started)
- [Backend service](applications--backend-service)
- [Turn execution](features--turn-execution)
- [SSE stream contract](api--sse-stream)

## Key source files

| File | Notes |
| --- | --- |
| `tools/fleet-tui/src/cli.ts` | Entry point and TTY guard |
| `tools/fleet-tui/src/tui/application.ts` | Pi-tui wiring and keybinding handlers |
| `tools/fleet-tui/src/tui/store.ts` | State types and reducer |
| `tools/fleet-tui/package.json` | Dependencies; pi-tui 0.82.0 only |
| `tools/fleet-tui/AGENTS.md` | Ownership and validation rules |
