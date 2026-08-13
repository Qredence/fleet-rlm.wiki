# Commands
Active contributors: Zachary BENSALEM


The slash-command surface: the registry, loopback-only TOML policy editing, autocomplete, the command presenter overlays, the draft store, and the artifact download path.

## Purpose

Slash commands give operators control over the client and the loopback backend: managing Sessions, pinning Skills and Attachments, browsing the Session Workspace, downloading Artifacts, switching profiles, editing policy settings, and re-running prompts. Commands are parsed from the editor line, dispatched to a handler, and report results as system messages in the same store. A second surface, the standalone `artifact` CLI mode, downloads and verifies committed Artifacts without starting the interactive screen.

## Directory layout

```text
tools/fleet-tui/src/
├── cli-core.ts         # parseArgs, saveArtifact, writeFileAtomic
├── fleet-api-client.ts # HTTP client (settings, skills, files, artifacts)
└── tui/
    ├── commands.ts          # registry, parseInput, handlers
    ├── command-presenter.ts # overlay-based presenter + settings editors
    ├── autocomplete.ts      # slash-command autocomplete
    ├── draft-store.ts       # per-Session draft persistence
    └── tests/
        ├── commands.test.ts
        └── command-presenter.test.ts
```

## Key abstractions

| Type | File | Description |
| --- | --- | --- |
| Command registry | `tools/fleet-tui/src/tui/commands.ts` | `registerCommand`, `parseInput`, and all handlers. |
| Command presenter | `tools/fleet-tui/src/tui/command-presenter.ts` | `PiCommandPresenter` overlays, `SkillSelector`, settings editors. |
| Autocomplete | `tools/fleet-tui/src/tui/autocomplete.ts` | `FleetAutocompleteProvider` plus argument completions. |
| Draft store | `tools/fleet-tui/src/tui/draft-store.ts` | Debounced per-Session persistence. |
| Download path | `tools/fleet-tui/src/cli-core.ts` | `saveArtifact`, `writeFileAtomic`, `runArtifactDownload`. |
| HTTP surface | `tools/fleet-tui/src/fleet-api-client.ts` | Settings, skills, sessions, files, and artifact requests. |

## Command registry

`tools/fleet-tui/src/tui/commands.ts` owns the registry. `registerCommand` adds a `CommandSpec` (name, description, usage, handler) to a map; `parseInput` trims the line, splits on whitespace, and returns a parsed command, a plain message, an unknown-command error, or empty. Handlers receive `CommandContext` with the store, the API client, cancellation, exit, submit, and an optional presenter. `tools/fleet-tui/src/tui/application.ts` wires the presenter (`PiCommandPresenter`) so commands with choices open overlays instead of dumping text.

| Command | Purpose |
| --- | --- |
| `/help` | List all commands (overlay or text). |
| `/clear` | Reset the local view without touching durable history. |
| `/sessions [search]` | List active Sessions; switch through the presenter. |
| `/resume <uuid>` | Resume a different Session. |
| `/rename <title>` | Rename the current Session. |
| `/cancel` | Request durable Run cancellation. |
| `/skills`, `/skill` | List Skills; pin up to four exact selections for the next Turn. |
| `/settings` | View and edit local TOML policy (loopback-only). |
| `/profiles` | Switch the active Fleet profile for the next restart. |
| `/volume [root]` | Show the Workspace Volume file tree. |
| `/status` | Session, Run, trace, token, tool, and step summary. |
| `/attach <path>…` | Upload local files as Attachments pinned to the next Turn; `list`/`clear` manage pins. |
| `/files [path]`, `/file <path>` | List and preview Session Workspace files. |
| `/file <path> save <local>` | Page through and atomically write a Workspace file locally. |
| `/artifact <id> <local>` | Download and verify a committed Artifact. |
| `/artifacts` | List Artifact ids from the current conversation. |
| `/redo` | Resubmit the last prompt with a fresh idempotency key. |
| `/reload` | Re-fetch committed Turns for the current Session. |
| `/trace` | Print the full MLflow trace ID. |
| `/theme [name]` | List or switch themes. |
| `/exit` | Exit the TUI. |

## /settings and /profiles: loopback TOML policy editing

`/settings` reads `GET /api/settings` and edits non-secret `config/fleet.toml` policy through `PATCH /api/settings` with a revision, scope, path, and value. The presenter builds a `SettingsList` of scopes and typed field editors: boolean and single-choice value pickers, a multi-choice toggle list, and a minimal text editor for text and string-list fields. `/profiles` reads `available_profiles` and `default_profile`, opens a dropdown, and PATCHes `config.default_profile` to switch the profile for the next restart.

Two constraints matter: the client never displays `.env` values, and saved changes require a Fleet restart to apply. The backend side is the loopback-only settings surface enforced by `require_loopback_client` in `src/fleet_rlm/api/dependencies.py`.

## Autocomplete

`tools/fleet-tui/src/tui/autocomplete.ts` provides slash-command completion through pi-tui's `CombinedAutocompleteProvider`. It builds a `SlashCommand` list from the registry and adds argument completions for `/resume` (Session ids via `listSessions`) and `/skill` (Skill names via `listSkills`). Completion triggers on a leading `/`; file-path completion is disabled.

## Command presenter

`tools/fleet-tui/src/tui/command-presenter.ts` implements the renderer-neutral `CommandPresenter` with pi-tui overlays: `showHelp`, `chooseSession`, `chooseSkills`, `chooseSetting`, `chooseTheme`, and `chooseProfile`. `SkillSelector` is a custom overlay component with fuzzy filtering and Space-to-toggle (max four selections). `TextSettingEditor` and `MultiChoiceEditor` are the small keyboard editors used by the settings flow. Every overlay restores editor focus when it closes.

## Draft store

`tools/fleet-tui/src/tui/draft-store.ts` persists the editor draft, pinned Skills, pinned Attachments, and the last prompt per Session to `$FLEET_TUI_STATE_DIR/<session-id>.json` (default `~/.local/share/fleet/tui/`). Writes are debounced (500 ms default), atomic (temp file plus rename), and best-effort: a failed write never crashes the TUI. Resuming a Session restores exactly what that Session had. `tools/fleet-tui/src/tui/application.ts` schedules debounced saves and flushes on exit.

## Artifact download and atomic writes

`tools/fleet-tui/src/cli-core.ts` owns the verified download path. `saveArtifact` calls `downloadArtifact`, requires `content-length` and `etag` (SHA-256) headers, streams to a `.part` temp file while hashing, fsyncs, verifies byte size and digest, then atomically renames. Any integrity failure removes the partial file. `writeFileAtomic` is the same temp-file-plus-fsync-plus-rename pattern used by `/file save`. `parseArgs` and `runArtifactDownload` implement the standalone mode: `pnpm start -- artifact <uuid> --output <path>` downloads without opening the interactive screen.

## Command flow

```mermaid
graph TD
    EDITOR[Editor line] --> PARSE[parseInput commands.ts]
    PARSE -->|plain message| RUNNER[RunController submit]
    PARSE -->|command| HANDLER[CommandSpec.handler]
    HANDLER --> API[FleetApiClient]
    API -->|PATCH /api/settings| POL[config/fleet.toml policy]
    API -->|GET /api/files| WS[Session Workspace]
    API -->|downloadArtifact| ART[saveArtifact cli-core.ts<br/>verify + atomic rename]
    HANDLER --> PRESENTER[PiCommandPresenter overlay]
    PRESENTER --> UI[SelectList / SettingsList / SkillSelector]
    HANDLER --> STORE[system message + store dispatch]
    DRAFT[DraftStore schedule/flush] --> FS["<session-id>.json"]
```

## Integration points

- HTTP: `tools/fleet-tui/src/fleet-api-client.ts` covers settings, skills, sessions, attachments, workspace files, and artifact content endpoints.
- Backend: `/api/settings` and `/api/files` routes are the loopback-only policy and Session Workspace surfaces.
- Store: command output lands as system or error messages via `tools/fleet-tui/src/tui/store.ts`.
- Validation: `tools/fleet-tui/src/tui/tests/commands.test.ts` and `tools/fleet-tui/src/tui/tests/command-presenter.test.ts`.

## Entry points for modification

- Add a command with `registerCommand` in `tools/fleet-tui/src/tui/commands.ts`; it appears automatically in `/help` and autocomplete.
- Add argument completions in `tools/fleet-tui/src/tui/autocomplete.ts`.
- Add a new overlay or settings editor in `tools/fleet-tui/src/tui/command-presenter.ts`.
- Change draft shape or persistence in `tools/fleet-tui/src/tui/draft-store.ts` and `tools/fleet-tui/src/tui/store.ts`.
- Change download verification in `tools/fleet-tui/src/cli-core.ts`.

## Key source files

| File | Role |
| --- | --- |
| `tools/fleet-tui/src/tui/commands.ts` | Command registry and handlers. |
| `tools/fleet-tui/src/tui/command-presenter.ts` | Overlay-based command UI. |
| `tools/fleet-tui/src/tui/autocomplete.ts` | Slash-command autocomplete. |
| `tools/fleet-tui/src/tui/draft-store.ts` | Per-Session draft persistence. |
| `tools/fleet-tui/src/cli-core.ts` | Arg parsing, artifact download, atomic writes. |
| `tools/fleet-tui/src/fleet-api-client.ts` | HTTP client for settings, files, artifacts. |

See the [fleet-tui index](applications--fleet-tui) for the client entry points and the [SSE pipeline](applications--fleet-tui--sse-pipeline) for the stream behind `/cancel` and `/redo`. The loopback-only settings policy is described on the [backend service](applications--backend-service) page.
