# Fleet TUI
Active contributors: Zachary BENSALEM, Zochory


The Fleet TUI (`tools/fleet-tui/`) is the only maintained user interface for Fleet RLM. The previous web frontend was removed; there is no browser runtime, no React, and no alternative client protocol. The TUI is a TypeScript application (Node ≥ 22.19, pnpm 11.15.1) built on `@earendil-works/pi-tui@0.84.2` as its only renderer.

## Purpose

Operators drive Fleet through this client: create or resume a Session, submit a Turn with an `Idempotency-Key`, watch live per-iteration RLM evidence stream over SSE (reasoning, interpreter code and output, tool calls, skills, artifacts, usage), and reload committed Turns on resume. The client holds no model, no Sandbox, and no credentials; every fact on screen arrives from the FastAPI backend over HTTP. Local state is limited to a debounced draft store under `FLEET_TUI_STATE_DIR` (default `~/.local/share/fleet/tui`).

## Directory layout

```text
tools/fleet-tui/
├── package.json                  # pi-tui 0.84.2, highlight.js 10.7.3, vitest 4, biome 2.5.8
├── AGENTS.md                     # ownership table and constraints
└── src/
    ├── cli.ts                    # node entry point: parse args, open TTY, hydrate, start
    ├── cli-core.ts               # arg parsing, verified atomic artifact download
    ├── fleet-api-client.ts       # typed HTTP client, FleetApiError
    ├── fleet-turn-stream.ts      # streamFleetTurn + StreamLifecycle grammar
    ├── sse.ts                    # SSE framing + generated chunk validation
    ├── generated/
    │   ├── openapi.ts            # generated HTTP types (make api-sync)
    │   └── fleet-ui-chunk-validation.ts  # generated validator tables (make api-sync)
    ├── tui/
    │   ├── application.ts        # FleetTuiApplicationImpl wiring
    │   ├── runner.ts             # RunController: active Run, cancel, errors
    │   ├── store.ts              # ConversationStore: dispatch + pure reduce
    │   ├── canonical.ts          # canonical event vocabulary (mirrors backend)
    │   ├── live-adapter.ts       # SSE chunks → canonical events
    │   ├── durable-adapter.ts    # FleetTurn parts → canonical events
    │   ├── turn-reducer.ts       # source-agnostic canonical → StoreEvent reducer
    │   ├── live-projection.ts    # LiveTurnProjector facade
    │   ├── durable-projection.ts # projectDurableTurns facade
    │   ├── projection-helpers.ts # message builder helpers
    │   ├── screen.ts             # FleetScreen layout (ScrollView, activity, editor, footer)
    │   ├── transcript.ts         # TranscriptComponent with per-message caching
    │   ├── message-renderer.ts   # per-kind message rendering
    │   ├── theme.ts, themes/palette.ts
    │   ├── commands.ts, command-presenter.ts, autocomplete.ts
    │   ├── keybindings.ts, keybinding-hints.ts
    │   └── tests/                # vitest suites beside their source level
    └── tests/                    # cli-core, fleet-api-client, fleet-turn-stream, sse tests
```

## Key abstractions

| Type / function | File | Role |
| --- | --- | --- |
| `run` / `createFleetTui` | `tools/fleet-tui/src/cli.ts`, `tools/fleet-tui/src/tui/application.ts` | Entry point and application factory |
| `FleetApiClient`, `FleetApiError` | `tools/fleet-tui/src/fleet-api-client.ts` | Typed REST client over the generated OpenAPI types |
| `streamFleetTurn`, `StreamLifecycle` | `tools/fleet-tui/src/fleet-turn-stream.ts` | Async generator enforcing the strict stream grammar |
| `parseSSE`, `parseUIChunk` | `tools/fleet-tui/src/sse.ts` | Frame splitting and generated shape validation |
| `ConversationStore` | `tools/fleet-tui/src/tui/store.ts` | Single mutable state; all changes via `dispatch` + pure `reduce` |
| `TurnEventReducer` | `tools/fleet-tui/src/tui/turn-reducer.ts` | Canonical events → store events, wire-source agnostic |
| `RunController` | `tools/fleet-tui/src/tui/runner.ts` | Owns the active Run execution and cancellation |
| `FleetScreen`, `TranscriptComponent` | `tools/fleet-tui/src/tui/screen.ts`, `tools/fleet-tui/src/tui/transcript.ts` | Alternate-screen layout and cached transcript rendering |

## How it works

```mermaid
graph LR
    CLI[tools/fleet-tui/src/cli.ts] --> APP[tools/fleet-tui/src/tui/application.ts]
    APP --> STORE[store.ts ConversationStore]
    APP --> RC[runner.ts RunController]
    RC --> API[fleet-api-client.ts]
    RC --> STREAM[fleet-turn-stream.ts]
    STREAM --> SSE[sse.ts validation]
    SSE --> LIVE[live-adapter.ts]
    LIVE --> RED[turn-reducer.ts]
    RED --> STORE
    APP --> DUR[durable-projection.ts]
    DUR --> RED
    STORE --> SCREEN[screen.ts + transcript.ts]
```

1. `run()` in `tools/fleet-tui/src/cli.ts` requires interactive stdin/stdout TTYs, creates a `FleetApiClient` against `--api-url` (default `http://127.0.0.1:8000`, overridable with `FLEET_API_URL`), and either creates a fresh Session or fetches the one passed by `--session`.
2. On resume, `listTurns()` pages all committed Turns (200 per page, cursor = `after_sequence`) and `projectDurableTurns()` in `tools/fleet-tui/src/tui/durable-projection.ts` converts them into `StoreEvent[]`; these become the atomic `session/hydrate` payload.
3. `createFleetTui()` builds the `ConversationStore`, `RunController`, pi-tui `Editor`, and `FleetScreen`, then hydrates the store in one dispatch.
4. Submission flows through `RunController` → `streamFleetTurn()` → live adapter/reducer → store; the render layer subscribes to store changes and re-renders the follow-end `ScrollView` transcript.

## Integration points

- Backend SSE contract: `src/fleet_rlm/api/sse.py` is the single owner of the public AI SDK UI v1 stream projection; the TUI's `tools/fleet-tui/src/sse.ts` is the strictest consumer and throws mid-stream on any shape violation. See [SSE transport contract](api--sse-stream).
- Canonical vocabulary: `tools/fleet-tui/src/tui/canonical.ts` mirrors `src/fleet_rlm/rlm/events.py` event for event. See [Canonical semantic events and unified reducer (P24)](features--canonical-events).
- Turn submission: `POST /api/sessions/{id}/turns` with an `Idempotency-Key` header generated per submission (`crypto.randomUUID()`), asserted against the `x-vercel-ai-ui-message-stream: v1` header.
- Cancellation: `PUT /api/runs/{runId}/cancellation`, driven by `RunController.cancelAndWait()`; a pre-stream cancel restores the draft to the editor.
- Artifact download: `GET /api/artifacts/{id}/content` with content-length + ETag integrity verification and temp-file/fsync/rename atomicity in `tools/fleet-tui/src/cli-core.ts`.
- Details of the pipelining and validation live on the [SSE pipeline](applications--fleet-tui--sse-pipeline) page; layouts and theming on [Rendering](applications--fleet-tui--rendering); slash commands and keybindings on [Commands](applications--fleet-tui--commands). The backend this client talks to is documented under [Backend systems overview](systems).

## Entry points for modification

- New slash command: `registerCommand()` in `tools/fleet-tui/src/tui/commands.ts`; help text and autocomplete pick it up automatically.
- New message kind or render behavior: extend `Message` in `tools/fleet-tui/src/tui/store.ts`, the reducer in `tools/fleet-tui/src/tui/turn-reducer.ts`, and `renderMessage` in `tools/fleet-tui/src/tui/message-renderer.ts`.
- New SSE chunk type: change must land in `src/fleet_rlm/api/ui_stream.py` and `src/fleet_rlm/api/sse.py` first, then `make api-sync` regenerates `tools/fleet-tui/src/generated/fleet-ui-chunk-validation.ts`; both `tools/fleet-tui/src/generated/` files are generated and must never be hand-edited.
- Validation lane: `make tui-check` (api-check + biome format:check + lint + tsc + vitest).

## Key source files

| File | Purpose |
| --- | --- |
| `tools/fleet-tui/src/cli.ts` | Node entry point; session create/resume and hydration |
| `tools/fleet-tui/src/cli-core.ts` | CLI options, usage text, atomic verified artifact save |
| `tools/fleet-tui/src/fleet-api-client.ts` | Typed HTTP client for sessions, turns, settings, files, artifacts |
| `tools/fleet-tui/src/fleet-turn-stream.ts` | Strict stream lifecycle grammar |
| `tools/fleet-tui/src/sse.ts` | SSE framing + generated chunk validation |
| `tools/fleet-tui/src/tui/application.ts` | Application wiring, editor, key input routing, drafts |
| `tools/fleet-tui/src/tui/store.ts` | Renderer-independent store and reducer |
| `tools/fleet-tui/package.json` | Dependency pins and pnpm scripts |
