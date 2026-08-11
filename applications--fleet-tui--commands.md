# Fleet TUI commands and operator controls
Active contributors: Zachary BENSALEM

Fleet TUI accepts ordinary prompt text and slash commands in the same editor.
Command parsing is local; command handlers use the typed API client for
Session, Skill, settings, profile, Volume, and cancellation operations.

See [Fleet TUI](applications--fleet-tui), [profiles and policy](features--profiles-and-policy),
[Skills](systems--skills), and [Artifacts](systems--artifacts).

## Command registry

`tools/fleet-tui/src/tui/commands.ts`
registers these commands:

| Command | Behavior |
| --- | --- |
| `/help` | Opens a keyboard-selectable command list; the fallback prints commands and keybindings |
| `/clear` | Clears only the local view; durable Session history is unchanged |
| `/sessions [title search]` | Lists active Sessions and opens a selector |
| `/rename <title>` | PATCHes the current Session title |
| `/resume <session-uuid>` | Fetches the Session and all committed Turn pages, then hydrates the store |
| `/cancel` | Requests cancellation of the active Run |
| `/skills` | Lists discoverable Skill cards and opens the multi-select picker |
| `/skill <name-or-id>` | Pins the current discoverable Skill version |
| `/skill <uuid>@<version>` | Pins an exact hidden Skill selection |
| `/skill clear` | Clears pending Skill selections |
| `/settings` | Opens local non-secret policy settings |
| `/profiles` | Selects the active profile for the next restart |
| `/volume [root]` | Lists a bounded Workspace Volume tree |
| `/status` | Prints Session, Run, trace, observed usage, Tools, steps, Skills, and message count |
| `/exit` | Stops the TUI |

Unknown commands become a local error message. Command autocomplete is
provided by
`tools/fleet-tui/src/tui/autocomplete.ts`;
it completes registered commands and fetches Session IDs or discoverable
Skill names for `/resume` and `/skill`. File completion is disabled.

## Sessions and local view

`/sessions` filters active Sessions through the API and lets the pi-tui
presenter choose one. `/resume` fetches the target Session and paginates
committed Turns in the API client, projects those durable parts, and
atomically hydrates the store. It preserves pending Skill selections across
the switch and reports whether prior Turns were found.

`/clear` only resets the local message/run view. It does not delete durable
history; a later `/resume` restores committed Turns. `/rename` changes only
the current Session title through the public PATCH endpoint and guards
against applying a response after the operator has switched Sessions.

## Skill selection

Skills are selected for the next accepted Turn, not installed into the TUI.
`/skills` loads public Skill cards; the overlay supports filtering, Space
toggle, Enter apply, and Escape cancel. The store caps selections at four
unique Skill IDs. Each selection carries the exact expected version sent as
`{ id, expected_version }` in the next Turn request.

`/skill name-or-id` resolves a discoverable card and pins its current version.
Hidden Skills cannot be guessed from the public list: an exact UUID plus
version (`/skill <uuid>@<version>`) is required. Re-pinning an ID updates its
version. Selections are consumed only after the stream opens, so a
pre-stream failure leaves them available for retry.

Live Skill events render activation/loading, trust, version, and affordance
evidence in the timeline. The client does not authorize or load Skill bodies;
the backend owns selection authorization and progressive disclosure.

## Settings and profiles

`/settings` reads and edits non-secret policy fields from `config/fleet.toml`
through the loopback settings API. The hierarchical keyboard selector moves
from scope to field to scalar/choice editor to confirmation. It sends the
settings revision, scope, path, and typed value in a PATCH request. The TUI
never displays `.env` values or provider credentials. A successful save
reports that Fleet must restart before policy changes apply.

`/profiles` reads available profiles and distinguishes the active running
profile from the profile selected for the next restart. Its selector writes
only `config.default_profile` through the same loopback policy endpoint,
including the current revision. Profile changes are not hot-reloaded; the
operator must restart Fleet. The client does not use ambient
`FLEET_CONFIG_PROFILE` or `FLEET_RUN_ENVIRONMENT` selectors.

## Cancellation and keybindings

The keybinding manager in
`tools/fleet-tui/src/tui/keybindings.ts`
defines:

| Key | Action |
| --- | --- |
| Enter | Submit the prompt |
| Shift+Enter | Insert a newline in the editor |
| Escape | Cancel an active Run while preserving the unsent editor draft |
| Ctrl+C | Clear editor text; press twice within 750 ms while empty to exit |
| Ctrl+D | Forward-delete in the editor; exit only when the editor is empty |
| Ctrl+Z | Suspend the process when using the real terminal |

Escape is ignored for cancellation while an overlay or autocomplete is
active. `/cancel` has the same durable cancellation path without changing the
draft. `RunController` aborts the fetch, sends one cancellation request when
the Run ID is known, and settles the local reducer as cancelled. Application
shutdown uses the same path and waits up to one second.

## Artifact download

Artifact download is a CLI mode rather than a slash command:

```bash
pnpm --dir tools/fleet-tui start -- \
  artifact <artifact-uuid> --output ./result.bin
```

`tools/fleet-tui/src/cli-core.ts`
requires the Artifact UUID and output path together. `saveArtifact()` requires
the API response to provide `content-length` and an ETag containing the
expected SHA-256, streams bytes to a unique sibling `.part` file, hashes and
counts them, calls `fsync`, closes the file, verifies both length and digest,
and atomically renames it to the requested path. Any failure closes the file,
removes the partial file, and leaves the destination untouched.

Artifacts observed in a Turn are rendered with name, kind, byte size, and
short ID. The download command is the explicit path for retrieving committed
content; it does not expose provider or Sandbox paths.

## Source and test map

| Concern | Full repository-root path |
| --- | --- |
| Command registry and handlers | `tools/fleet-tui/src/tui/commands.ts` |
| pi-tui overlays for help, Sessions, Skills, settings, profiles | `tools/fleet-tui/src/tui/command-presenter.ts` |
| Slash-command autocomplete | `tools/fleet-tui/src/tui/autocomplete.ts` |
| Keybindings and interactive lifecycle routing | `tools/fleet-tui/src/tui/keybindings.ts`, `tools/fleet-tui/src/tui/application.ts` |
| Cancellation controller | `tools/fleet-tui/src/tui/runner.ts` |
| CLI argument parsing and verified download | `tools/fleet-tui/src/cli-core.ts` |
| Command and overlay tests | `tools/fleet-tui/src/tui/tests/commands.test.ts`, `tools/fleet-tui/src/tui/tests/command-presenter.test.ts`, `tools/fleet-tui/src/tui/tests/application.test.ts` |
| CLI/download tests | `tools/fleet-tui/src/tests/cli-core.test.ts`, `tools/fleet-tui/src/tests/cli.test.ts` |

## Related pages

- [SSE pipeline](applications--fleet-tui--sse-pipeline)
- [Rendering and state projection](applications--fleet-tui--rendering)
- [Profiles and policy](features--profiles-and-policy)
- [Skills progressive disclosure](features--skills-progressive-disclosure)
- [Artifact publication](features--artifacts-publication)
