# Commands

Active contributors: Zachary BENSALEM, Zochory

The command surface covers three things: slash commands registered in `tools/fleet-tui/src/tui/commands.ts`, the keybinding layer, and the non-interactive CLI paths (artifact download) in `tools/fleet-tui/src/cli-core.ts`. Submission, cancellation, and the active Run belong to `RunController` in `tools/fleet-tui/src/tui/runner.ts`.

## Purpose

Everything an operator types or presses routes through `parseInput` (message vs. slash command vs. unknown command), a pi-tui `KeybindingsManager`, or the `RunController`. Presentation of command UIs (help lists, pickers) goes through the renderer-neutral `CommandPresenter` interface backed by pi-tui overlays, keeping `commands.ts` free of pi-tui imports except for formatting.

## Directory layout

```text
tools/fleet-tui/src/
├── cli.ts                    # entry: run() → createFleetTui
├── cli-core.ts               # parseArgs, tuiUsage, saveArtifact, writeFileAtomic
└── tui/
    ├── commands.ts           # registerCommand registry, parseInput, CommandContext (867 lines)
    ├── command-presenter.ts  # PiCommandPresenter: overlay pickers for help/session/skill/settings/theme/profile
    ├── autocomplete.ts       # FleetAutocompleteProvider: slash + session/skill argument completion
    ├── keybindings.ts        # fleet.* binding registrations
    ├── keybinding-hints.ts   # keyHint/keyText formatting
    └── runner.ts             # RunController: start, cancel, cancelAndWait, error mapping
```

## Key abstractions

| Type / function | File | Role |
| --- | --- | --- |
| `registerCommand`, `parseInput`, `CommandSpec`, `CommandContext` | `tools/fleet-tui/src/tui/commands.ts` | Command registry and input classification |
| `CommandPresenter` (interface), `PiCommandPresenter` | `tools/fleet-tui/src/tui/commands.ts`, `tools/fleet-tui/src/tui/command-presenter.ts` | Renderer-neutral picker contract; pi-tui overlay implementation |
| `FleetAutocompleteProvider` | `tools/fleet-tui/src/tui/autocomplete.ts` | `/` trigger; session and skill argument completion |
| `fleetKeybindings` | `tools/fleet-tui/src/tui/keybindings.ts` | escape, ctrl+c, ctrl+d, ctrl+z, ctrl+o registrations |
| `RunController` | `tools/fleet-tui/src/tui/runner.ts` | Owns the active Run, submission, and cancellation |
| `saveArtifact`, `writeFileAtomic`, `runArtifactDownload` | `tools/fleet-tui/src/cli-core.ts` | Verified atomic artifact downloads |

## Slash command registry

`parseInput` splits on whitespace after a leading `/`; an unknown name becomes an error message in the transcript, and anything else is a Turn prompt. Registered commands (name — description):

| Command | Purpose |
| --- | --- |
| `/help` | Overlay list of all commands |
| `/clear` | Reset local view; durable history untouched |
| `/sessions`, `/resume`, `/rename` | Find/switch sessions, rehydrate committed Turns, rename current session |
| `/cancel` | Cancel the current run |
| `/skills`, `/skill` | List or pin/clear Skills for the next Turn (max 4 pinned) |
| `/settings` | View/edit non-secret `config/fleet.toml` policy via the loopback API; restart required |
| `/profiles` | PATCH `config.default_profile`; restart required |
| `/volume`, `/files`, `/file` | Workspace Volume tree; list/stat/read the `files/` root via `/api/files` |
| `/attach` | Upload local files as Attachments pinned to the next Turn (max 8) |
| `/artifact`, `/artifacts` | List conversation Artifacts; download and verify one to a local path |
| `/redo` | Resubmit the last prompt under a fresh idempotency key |
| `/reload` | Re-fetch committed Turns and rehydrate |
| `/status` | Session, run, and token usage summary |
| `/trace` | Show the full MLflow trace id of the current Run |
| `/theme` | List or switch the color theme |
| `/exit` | Exit the TUI |

## Keybindings

`tools/fleet-tui/src/tui/keybindings.ts` registers five `fleet.*` actions through pi-tui's `KeybindingsManager` with module augmentation:

- `fleet.interrupt` (Escape): cancel the active Run, unless an overlay or autocomplete is open
- `fleet.clearOrExit` (Ctrl+C): clear the editor; pressed twice within 750 ms while empty, exits
- `fleet.exit` (Ctrl+D): exit when the editor is empty
- `fleet.suspend` (Ctrl+Z): SIGTSTP the process, restart the UI on SIGCONT
- `fleet.toggleFold` (Ctrl+O): fold/unfold the newest tool/code/output card

`keyHint`/`keyText` in `tools/fleet-tui/src/tui/keybinding-hints.ts` format these registrations into footer text such as `esc cancel`.

## Run submission and cancellation

`RunController.start()` in `tools/fleet-tui/src/tui/runner.ts` allows one active Run at a time (a second `start` while active returns the existing controller). It dispatches `user/submit` with pending skill selections and attachment ids, stores the `AbortController` in the store, and consumes `streamFleetTurn` chunks through `LiveTurnProjector`. Submission of pending pins is consumed only on `onStreamOpen`; on a pre-stream failure the draft is restored to the editor via `onPreStreamFailure`.

Cancellation has two levels: `controller.abort()` stops the local stream, and `ensureCancellation` issues exactly one `PUT /api/runs/{runId}/cancellation` once the run id is known (from the `X-Fleet-Run-ID` header or, authoritatively, the `start` chunk's `messageId`). A stream that fails after opening dispatches `run/interrupted` and appends an error message suggesting `/resume <sessionId>`; the prompt is never replayed automatically. `cancelAndWait(1000)` is used by `/exit` and overlay presenters so a busy Run settles before teardown.

## Artifact downloads

`saveArtifact` in `tools/fleet-tui/src/cli-core.ts` is shared by the CLI (`pnpm start -- artifact <uuid> --output <path>`) and the `/artifact` slash command. It requires the response's `content-length` and `etag` headers, streams to a hidden `.{name}.{uuid}.part` sibling, verifies byte count and SHA-256 against the ETag, fsyncs, and renames into place. Any failure closes and removes the temp file; a partial artifact can never appear at the target path. `writeFileAtomic` provides the same temp+rename discipline for raw bytes (used by `/file` save).

## Autocomplete

`FleetAutocompleteProvider` in `tools/fleet-tui/src/tui/autocomplete.ts` triggers on `/` and wraps pi-tui's `CombinedAutocompleteProvider` with one SlashCommand per registered spec. Argument completions exist for `/resume` (searches `listSessions`, limit 20) and `/skill` (filters `listSkills` by name). File completion is disabled regardless of context.

## Integration points

- Backend endpoints called from commands: sessions, turns, skills, settings, volume, files, attachments, artifacts, runs — all through `FleetApiClient` in `tools/fleet-tui/src/fleet-api-client.ts`; see [REST endpoints](api--rest-endpoints).
- The chunk stream consumed by `RunController` is documented in [SSE pipeline](applications--fleet-tui--sse-pipeline).
- Drafts pinned by these commands persist via `DraftStore` in `tools/fleet-tui/src/tui/draft-store.ts`; rendering of the resulting messages is described in [Rendering](applications--fleet-tui--rendering).
- The `fleet cli` supervisor that launches this client is documented in [Fleet CLI](applications--fleet-cli).

## Entry points for modification

- Add a command: `registerCommand({ name, description, usage, handler })` in `tools/fleet-tui/src/tui/commands.ts`; it appears in `/help`, CLI usage, and autocomplete without further wiring.
- Add a picker UI: extend the `CommandPresenter` interface in `commands.ts` and implement it in `tools/fleet-tui/src/tui/command-presenter.ts` using `ui.showOverlay`.
- Change cancellation semantics: `tools/fleet-tui/src/tui/runner.ts`; tests in `tools/fleet-tui/src/tui/tests/runner.test.ts` (581 lines) cover abort-before-start, header run-id fallback, and interrupted-stream recovery hints.

## Key source files

| File | Purpose |
| --- | --- |
| `tools/fleet-tui/src/tui/commands.ts` | Slash command registry and handlers (867 lines) |
| `tools/fleet-tui/src/tui/command-presenter.ts` | Overlay pickers for help/session/skill/settings/theme/profile (471 lines) |
| `tools/fleet-tui/src/tui/autocomplete.ts` | Slash and argument completion provider (83 lines) |
| `tools/fleet-tui/src/tui/keybindings.ts` | `fleet.*` keybinding registrations (23 lines) |
| `tools/fleet-tui/src/tui/keybinding-hints.ts` | Hint formatting (43 lines) |
| `tools/fleet-tui/src/tui/runner.ts` | Run lifecycle and cancellation (175 lines) |
| `tools/fleet-tui/src/cli-core.ts` | CLI args, usage text, atomic artifact downloads (146 lines) |
