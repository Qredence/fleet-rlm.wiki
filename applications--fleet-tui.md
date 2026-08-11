# Fleet TUI
Active contributors: Zachary BENSALEM

Fleet TUI is the maintained Node 22+ operator client for Fleet RLM. It is a
standalone pi-tui process under
`tools/fleet-tui/`. It
connects to the Python service over HTTP and the AI SDK UI v1 SSE stream; it
does not run a model, hold provider credentials, or own Daytona resources.

See the [application map](applications), [system
architecture](overview--architecture), and [native streaming
feature](features--native-streaming).

## Startup and application lifecycle

The executable entry point in
`tools/fleet-tui/src/cli.ts`
performs two distinct jobs:

1. It handles the `artifact <uuid> --output <path>` batch path before requiring
   an interactive terminal.
2. It creates a `FleetApiClient`, creates or fetches a Session, projects
   committed Turns when resuming, prints the Session ID, and starts the
   pi-tui application.

`createFleetTui()` constructs one renderer-independent
`ConversationStore`, a `RunController`, pi-tui `Editor`, `FleetScreen`, and
autocomplete provider. It hydrates the store before the screen is attached,
then focuses the editor when `start()` calls `TuiMainScreen.start()`.

During startup, the application:

- installs Fleet keybindings and slash-command autocomplete;
- subscribes to store changes so submit state, terminal progress, and redraws
  follow the reducer state;
- starts pi-tui and queries the terminal color scheme unless disabled for a
  test terminal;
- handles suspend, interrupt, clear-or-exit, and empty-editor exit input.

During shutdown, `stop()` first requests cancellation and waits up to one
second when a Run is active. It then unsubscribes, disposes the activity
loader, clears terminal progress, stops pi-tui, drains pending input, and
resolves the application promise. A second stop request shares the same
in-flight promise.

## One Turn through the client

```text
editor submit
  -> parseInput
  -> RunController.start
  -> ConversationStore: user/submit
  -> FleetApiClient.streamTurn
  -> parseSSE + parseUIChunk
  -> StreamLifecycle.accept
  -> LiveTurnProjector.push
  -> ConversationStore.dispatch
  -> FleetScreen / TranscriptComponent render
```

The controller passes a stable idempotency key to the API, forwards up to four
pending Skill selections, records the Run ID from the response header as an
early cancellation fallback, and replaces it with the authoritative
`start.messageId` when that chunk arrives. Each validated chunk becomes one or
more store events. Live and durable replay use the same `Message` union and
the same terminal renderers.

The backend owns the durable Turn and commit boundary. If the client receives
an interrupted stream after headers opened, it marks the local Run
`interrupted` and tells the operator to reload committed history with
`/resume`; it does not replay the prompt automatically. A pre-stream failure
restores the editor draft and reports the API error with its correlation ID
when available.

## Operator timeline

The screen is a monochrome-friendly, white-and-gray execution timeline. It
keeps messages chronologically complete, statically expanded, and suitable for
native terminal scrollback. It does not capture the mouse, clip old messages,
or maintain an internal transcript viewport.

The timeline can show:

- user, assistant, and system Markdown;
- live reasoning, RLM code, and interpreter output;
- Tool input/output and pending, running, success, or error status;
- Skill activation/loading, Attachments, warnings, structured Results,
  Artifacts, usage, and errors;
- an activity loader for preparation, RLM steps, Tool execution, replay, and
  cancellation;
- a footer with observed token counts, execution metrics, outcome, and replay
  state.

Provider telemetry is evidence, not an estimate: absent input or output
tokens render as `—`. Terminal-bound text is sanitized before rendering, and
Tool/structured values are redacted for credential-like keys.

## Source ownership

| Concern | Full repository-root source path |
| --- | --- |
| CLI parsing, Session bootstrap, and Artifact batch path | `tools/fleet-tui/src/cli.ts`, `tools/fleet-tui/src/cli-core.ts` |
| HTTP API client and typed API aliases | `tools/fleet-tui/src/fleet-api-client.ts` |
| Stream opening, retry, and lifecycle grammar | `tools/fleet-tui/src/fleet-turn-stream.ts` |
| SSE framing and UI chunk validation | `tools/fleet-tui/src/sse.ts` |
| pi-tui lifecycle and input routing | `tools/fleet-tui/src/tui/application.ts` |
| Run cancellation and projection dispatch | `tools/fleet-tui/src/tui/runner.ts` |
| State and pure reducer | `tools/fleet-tui/src/tui/store.ts` |
| Live/reload projection | `tools/fleet-tui/src/tui/projection.ts` |
| Timeline, activity, and footer | `tools/fleet-tui/src/tui/screen.ts`, `tools/fleet-tui/src/tui/transcript.ts` |
| Message renderers and command overlays | `tools/fleet-tui/src/tui/message-renderer.ts`, `tools/fleet-tui/src/tui/command-presenter.ts` |
| Slash commands and policy editing | `tools/fleet-tui/src/tui/commands.ts` |

## Related pages

- [SSE pipeline](applications--fleet-tui--sse-pipeline)
- [Rendering and state projection](applications--fleet-tui--rendering)
- [Commands and operator controls](applications--fleet-tui--commands)
- [API SSE contract](api--sse-stream)
- [Skills](systems--skills)
- [Artifacts](systems--artifacts)
