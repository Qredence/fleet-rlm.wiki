# Commands

Fleet TUI exposes its operator surface through slash commands parsed in `tools/fleet-tui/src/tui/commands.ts`, interactive overlays implemented in `tools/fleet-tui/src/tui/command-presenter.ts`, and Arg completion in `tools/fleet-tui/src/tui/autocomplete.ts`. A one-shot artifact download mode outside the interactive UI lives in `tools/fleet-tui/src/cli-core.ts`.

## Purpose

Commands handle everything that is not a Turn prompt: session management, skill selection, loopback policy editing, volume inspection, and exit. Each command is a registered `CommandSpec` (`name`, `description`, `usage`, `handler`) that receives a `CommandContext` with the store, the API client, a cancellation hook, an exit hook, and an optional `CommandPresenter`.

## Key abstractions

| Abstraction | File | Responsibility |
| --- | --- | --- |
| `registerCommand`, `parseInput` | `tools/fleet-tui/src/tui/commands.ts` | Registry and input classification: `command`, `message`, `unknown-command`, `empty` |
| `CommandContext` | `tools/fleet-tui/src/tui/commands.ts` | Dependency bundle passed to every handler |
| `PiCommandPresenter` | `tools/fleet-tui/src/tui/command-presenter.ts` | `CommandPresenter` backed by pi-tui `SelectList` overlays; restores editor focus after close |
| `SkillSelector`, `SettingsSelector` | `tools/fleet-tui/src/tui/command-presenter.ts` | Custom multi-select and policy-edit overlay components |
| `FleetAutocompleteProvider` | `tools/fleet-tui/src/tui/autocomplete.ts` | Autocomplete triggered on `/`; live session and skill argument suggestions |
| `saveArtifact` | `tools/fleet-tui/src/cli-core.ts` | Verified artifact download to disk |

## Command surface

| Command | Behavior |
| --- | --- |
| `/help` | Overlay picker that inserts a command into the editor, or a plain text list |
| `/clear` | Dispatches `clear`; durable history is untouched and returns on resume |
| `/sessions [search]` | Lists active sessions (limit 100) or opens a session picker overlay |
| `/rename <title>` | PATCHes the session, then re-inits store session state if still current |
| `/resume <uuid>` | Fetches session plus turns, hydrates atomically, preserves pending skills |
| `/cancel` | Cancels the active run through the context hook |
| `/skills` | Lists discoverable skill cards or opens the multi-select `SkillSelector` |
| `/skill <name-or-id>` | Pins the current version of a skill; `/skill <uuid>@<version>` pins hidden skills; `/skill clear` empties the set; at most 4 unique skills |
| `/settings` | Views or edits non-secret `config/fleet.toml` policy; never shows `.env`; restart required |
| `/profiles` | Switches `config.default_profile` via PATCH with revision; restart required |
| `/volume [root]` | Renders the workspace volume tree (directories plus paths), with truncation notice |
| `/status` | Session, run phase, delivery, trace id, committed usage, tools, steps, skills, message count |
| `/exit` | Stops the application |

Interactive commands refuse to open the session picker while a run is busy (submitting, running, cancelling). CLI usage text listing a subset of commands lives in `tuiUsage()` in `tools/fleet-tui/src/cli-core.ts`.

## Skill selection flow

Pinned skills live in `state.pendingSkillSelections` as `{id, expectedVersion, displayName}` records, capped at four. When the operator submits a prompt, `application.ts` maps them to the wire shape `{id, expected_version}` and passes them to `RunController.start`; when the SSE stream actually opens, a `skill-selection/consume` event removes only the selections that were sent, so a pre-stream failure leaves the pins intact for the retrying draft.

## Autocomplete

`FleetAutocompleteProvider` triggers on `/` only, wrapping pi-tui `CombinedAutocompleteProvider`. Argument completion is wired per command: `/resume` queries `listSessions` with the typed prefix, and `/skill` queries `listSkills`. File completion is disabled (`shouldTriggerFileCompletion` returns false).

## Artifact download

The CLI can run non-interactively as `pnpm start -- artifact <uuid> --output <path>` before any TTY check. The flow in `tools/fleet-tui/src/cli-core.ts` downloads `/api/artifacts/{id}/content`, requires `content-length` and `etag` headers, streams into a hidden `.part` file in the target directory, verifies byte count and SHA-256 digest against the ETag (weak `W/` prefix and quotes stripped), fsyncs, then renames atomically. Any failure deletes the `.part` file, so the output path is never partially written. `parseArgs` requires `artifact` and `--output` to be passed together.

## Integration points

- All API calls go through `FleetApiClient`; see [sse-pipeline.md](applications--fleet-tui--sse-pipeline).
- Settings and profiles edit the same loopback policy the backend exposes; see backend page [../backend-service.md](applications--backend-service).
- State changes ride the same dispatch path described in [rendering.md](applications--fleet-tui--rendering).

## Entry points for modification

- Add a command: register a `CommandSpec` in `commands.ts`; both `/help` and autocomplete pick it up automatically. Add argument completion in `autocomplete.ts` and an overlay method on `CommandPresenter` and `PiCommandPresenter` if it needs interaction.
- Change skill pin rules: the 4-skill cap exists in both the reducer (`skill-selection/pin`) and the `/skill` handler; update both.
- Change artifact verification: `saveArtifact` in `cli-core.ts`; `src/tests/cli.test.ts` pins the pairing and integrity behavior.

## Key source files

| File | Notes |
| --- | --- |
| `tools/fleet-tui/src/tui/commands.ts` | Registry and the 13 handlers |
| `tools/fleet-tui/src/tui/command-presenter.ts` | Overlay implementations |
| `tools/fleet-tui/src/tui/autocomplete.ts` | Slash and argument completion |
| `tools/fleet-tui/src/cli-core.ts` | CLI flags and verified artifact download |
| `tools/fleet-tui/src/tui/tests/commands.test.ts`, `command-presenter.test.ts`, `src/tests/cli.test.ts` | Behavior coverage |

## Related pages

- [Fleet TUI](applications--fleet-tui)
- [Rendering](applications--fleet-tui--rendering)
- [SSE pipeline](applications--fleet-tui--sse-pipeline)
