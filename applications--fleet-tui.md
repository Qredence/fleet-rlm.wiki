# Fleet TUI
Active contributors: Zachary BENSALEM


The fleet-tui terminal client is the only maintained UI for Fleet RLM. It is a TypeScript application built on `@earendil-works/pi-tui@0.84.0` that renders the backend's AI SDK UI v1 SSE contract as a chronological operator timeline. It runs no model, Harness agent, or Sandbox: every fact on screen comes from the backend over HTTP and SSE.

## Purpose

Operators drive Fleet through this client. The TUI creates or resumes a Session, submits a Turn with an idempotency key, and projects live SSE chunks (reasoning, RLM code and output, tools, skills, artifacts, usage) into a renderer-neutral store. The transcript viewport follows the newest output, tool/code/output cards fold with Ctrl+O, and durable committed Turns reload through the same projection path. It requires Node >= 22.19 and pnpm, and is validated by `make tui-check`.

## Directory layout

```text
tools/fleet-tui/
├── package.json                  # pi-tui 0.84.0, highlight.js 10.7.3, pnpm@10.33.2
├── tsconfig.json, biome.json
└── src/
    ├── cli.ts                    # entry point (#!/usr/bin/env node)
    ├── cli-core.ts               # arg parsing, atomic artifact download
    ├── fleet-api-client.ts       # typed HTTP client + FleetApiError
    ├── fleet-turn-stream.ts      # strict SSE stream lifecycle
    ├── sse.ts                    # frame/chunk validation
    ├── generated/
    │   ├── openapi.ts            # generated HTTP types (make api-sync)
    │   └── fleet-ui-chunk-validation.ts  # generated chunk validator tables
    ├── tui/
    │   ├── application.ts        # pi-tui main-screen lifecycle
    │   ├── runner.ts             # active Run and cancellation
    │   ├── live-projection.ts    # live SSE chunk -> store events
    │   ├── durable-projection.ts # durable reload -> store events
    │   ├── projection-helpers.ts # shared message builders
    │   ├── store.ts              # atomic hydration, dispatch + pure reduce
    │   ├── screen.ts             # alternate-screen layout
    │   ├── transcript.ts         # transcript rendering with caching
    │   ├── message-renderer.ts   # per-kind message rendering
    │   ├── terminal-text.ts      # terminal-safe text sanitization
    │   ├── syntax-highlight.ts   # highlight.js subset for code cards
    │   ├── commands.ts           # slash command registry
    │   ├── command-presenter.ts  # pi-tui overlays for commands
    │   ├── autocomplete.ts       # slash-command autocomplete
    │   ├── draft-store.ts        # per-Session draft persistence
    │   ├── theme.ts              # theme engine + adaptive contrast
    │   ├── themes/palette.ts     # builtin palettes + custom JSON themes
    │   ├── keybindings.ts        # fleet keybinding names
    │   ├── keybinding-hints.ts   # dim key hint formatting
    │   ├── working-icon.ts       # ◇ ◈ ◆ ◈ pulse frames
    │   ├── format.ts             # duration/bytes/tokens/short-id formatters
    │   ├── usage-summary.ts      # observed token normalization
    │   ├── execution-summary.ts  # per-Run telemetry summary
    │   ├── tests/                # Vitest tests
    │   └── transcript.bench.ts
    └── tests/                    # stream, SSE, API client, CLI tests
```

## Key abstractions

| Type | File | Description |
| --- | --- | --- |
| Entry point | `tools/fleet-tui/src/cli.ts` | Parses options, creates or resumes a Session, hydrates durable turns, starts the TUI. |
| Options + artifact CLI | `tools/fleet-tui/src/cli-core.ts` | `parseArgs`, `saveArtifact`, `writeFileAtomic`, `runArtifactDownload`. |
| HTTP client | `tools/fleet-tui/src/fleet-api-client.ts` | Typed requests for sessions, turns, settings, skills, attachments, workspace files, artifacts; `FleetApiError`. |
| Stream lifecycle | `tools/fleet-tui/src/fleet-turn-stream.ts` | `streamFleetTurn` async generator plus the `StreamLifecycle` ordering grammar. |
| Frame validation | `tools/fleet-tui/src/sse.ts` | `parseSSE` splits `data:` frames; `parseUIChunk` validates each chunk. |
| Live projection | `tools/fleet-tui/src/tui/live-projection.ts` | `LiveTurnProjector.push` turns one chunk into store events. |
| Durable projection | `tools/fleet-tui/src/tui/durable-projection.ts` | `projectDurableTurns` re-projects committed Turn parts. |
| Store | `tools/fleet-tui/src/tui/store.ts` | `ConversationStore` with `dispatch` and a pure `reduce`; atomic hydration. |
| Run control | `tools/fleet-tui/src/tui/runner.ts` | `RunController` starts a Turn and owns cancellation. |
| Screen layout | `tools/fleet-tui/src/tui/screen.ts` | `FleetScreen` VStack: transcript ScrollView, activity strip, editor, footer. |
| Application lifecycle | `tools/fleet-tui/src/tui/application.ts` | `createFleetTui` wires store, editor, screen, keybindings, theme, drafts. |
| Themes | `tools/fleet-tui/src/tui/theme.ts` | `FleetTheme` ANSI factory, adaptive surfaces, persisted selection. |

## How it works

```mermaid
graph TD
    CLI[cli.ts run] --> SESSION[create or resume Session]
    SESSION --> HYDRATE[projectDurableTurns<br/>listTurns]
    HYDRATE --> STORE[ConversationStore<br/>session/hydrate]
    EDITOR[Editor submit] --> PARSE[parseInput]
    PARSE -->|message| RUNNER[RunController.start]
    RUNNER --> STREAM[streamFleetTurn<br/>fleet-turn-stream.ts]
    STREAM --> SSE[parseSSE + parseUIChunk<br/>sse.ts]
    SSE --> PROJECT[LiveTurnProjector.push]
    PROJECT --> STORE
    STORE --> SCREEN[FleetScreen render<br/>transcript/activity/footer]
    STORE --> DRAFT[DraftStore<br/>per-Session persistence]
```

A submitted prompt goes through `parseInput`; a plain message starts a Run through `RunController`, which opens the SSE stream, validates every frame, projects chunks into store events, and the screen re-renders. See the [SSE pipeline](applications--fleet-tui--sse-pipeline) and [Rendering](applications--fleet-tui--rendering) pages for the detail.

## Integration with the backend SSE contract

The single client protocol is the AI SDK UI v1 stream projected by `src/fleet_rlm/api/sse.py` and typed by `src/fleet_rlm/api/ui_stream.py`. The TUI posts `POST /api/sessions/{id}/turns` with an `Idempotency-Key`, checks the `X-Vercel-AI-UI-Message-Stream: v1` response header, and reads `X-Fleet-Run-ID` as a fallback run id. The backend's `AISDKUIProjector` emits typed chunks; the TUI's generated validator in `tools/fleet-tui/src/generated/fleet-ui-chunk-validation.ts` is the strictest consumer of that contract, and `make api-sync` regenerates it from `openapi.yaml`. Cross-process Session resume requires the configured database and re-projects committed Turns through the durable projection. The full pipeline is on the [SSE pipeline](applications--fleet-tui--sse-pipeline) page, the server side on the [backend service](applications--backend-service) page, and the [Turn pipeline](systems--turn-pipeline) explains the backend lifecycle it observes.

## Entry points for modification

- Change client startup, session creation, or durable hydration in `tools/fleet-tui/src/cli.ts`.
- Add a CLI option or artifact-mode behavior in `tools/fleet-tui/src/cli-core.ts`.
- Wire new store events into the app in `tools/fleet-tui/src/tui/application.ts` and `tools/fleet-tui/src/tui/store.ts`.
- Change live chunk handling in `tools/fleet-tui/src/tui/live-projection.ts`; durable reload in `tools/fleet-tui/src/tui/durable-projection.ts`.
- Change the transport contract on the backend (`src/fleet_rlm/api/ui_stream.py` and `src/fleet_rlm/api/sse.py`), then run `make api-sync` and `make api-check`.

## Key source files

| File | Role |
| --- | --- |
| `tools/fleet-tui/src/cli.ts` | Entry point. |
| `tools/fleet-tui/src/cli-core.ts` | Arg parsing and artifact download. |
| `tools/fleet-tui/src/fleet-api-client.ts` | Typed HTTP client. |
| `tools/fleet-tui/src/fleet-turn-stream.ts` | Strict stream lifecycle. |
| `tools/fleet-tui/src/sse.ts` | SSE framing and chunk validation. |
| `tools/fleet-tui/src/tui/application.ts` | Main-screen lifecycle. |
| `tools/fleet-tui/src/tui/store.ts` | Atomic store. |
| `tools/fleet-tui/src/tui/screen.ts` | Alternate-screen layout. |
| `src/fleet_rlm/api/sse.py` | Backend SSE projection (contract source). |
| `src/fleet_rlm/api/ui_stream.py` | Typed live chunk union (contract source). |

See also [Fleet CLI](applications--fleet-cli) for the supervised launch path, and [Architecture](overview--architecture) for the system context.
