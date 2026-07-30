# Preparation

Preparation turns one claimed `ExecuteTurn` into an immutable `RLMExecutionContext` before any SSE header is sent. `DefaultTurnPreparer` in `src/fleet_rlm/chat/turn_preparation.py` owns the exact prepare-before-stream boundary: acquire the Run environment, stage Attachments, build capabilities, and assemble the execution context with all resources attached.

## Purpose

The boundary matters because of the error contract: preparation failures are ordinary HTTP errors, while failures after the stream starts are sanitized terminal events. `TurnCoordinator.open()` completes preparation before handing the route an `OpenedTurnStream`, so everything in this page happens pre-headers.

## Key abstractions

| Type | Role |
| --- | --- |
| `DefaultTurnPreparer` | Environment-neutral preparation pipeline |
| `PreparedTurn` | `RLMExecutionContext` + artifact sink + resource handle + optional result snapshot sink |
| `RunEnvironment` | Interpreter, attachment sink, artifact sink, release callback, optional snapshot sink and child interpreter factory |
| `RunEnvironmentProvider` (Protocol) | Acquires one environment per Turn (Deno in-process, Daytona sandbox lease) |
| `RunAttachmentPreparer` (Protocol) | Stages selected Attachments into the Run's sink |
| `CapabilityPreparer` (Protocol) | Builds `PreparedCapabilities` (tools, skills, event views) |
| `_PreparedTurnResources` | Idempotent async close over environment release, capability close, staged removal |

## How it works

```mermaid
flowchart TD
    P[prepare ExecuteTurn deadline] --> C0{cancellation requested?}
    C0 -->|yes| CE[TurnPreparationCancelledError]
    C0 -->|no| AC[acquire RunEnvironment]
    AC --> ST[stage attachments into sink]
    ST --> CP[prepare capabilities with poll loop]
    CP --> C1{cancellation / deadline?}
    C1 -->|yes| RB[release env, close capabilities, remove staged] --> EX[raise typed error]
    C1 -->|no| CX[build RLMExecutionContext]
    CX --> PT[PreparedTurn + resources]
```

### Steps

1. **Cancellation probe.** Checked before and after the work block. Persistence-flavored failures (`DatabaseConnectionError`, `OSError`, `SQLAlchemyError`) become `TurnPreparationUnavailableError` with closed messages like `"Turn cancellation status is unavailable"`.
2. **Environment acquire.** Any provider failure is wrapped as `TurnPreparationUnavailableError("Turn environment is unavailable")`. The phase span records whether an interpreter and a snapshot sink exist.
3. **Attachment staging.** `RunAttachmentPreparer.prepare_run()` copies selected Attachments into the environment's sink under the Run scope; all persistence errors collapse into `TurnPreparationUnavailableError`.
4. **Capability build.** `_prepare_capabilities()` runs the `CapabilityPreparer` task with a 50 ms poll loop so a cancellation request or the deadline interrupts promptly (`TurnPreparationCancelledError` / `TurnPreparationTimeoutError`); it never waits on a stuck capability task.
5. **Error rollback.** Any failure releases the environment, closes capabilities, and removes staged attachments through a shielded, reversed cleanup chain.
6. **Context assembly.** The `RLMExecutionContext` carries request text, the session context manifest, model bundle, options, deadline, interpreter, prepared Attachment metadata, capabilities, preparation notices, `RunAuthority`, the selected-Skill count, the child interpreter factory, and recursive RLM options.

Preparation errors are typed and closed (`TurnPreparationError` family: cancelled, timeout, validation, integrity, unavailable), which is what lets the coordinator classify them as `preparation_failed`.

## Session context manifest

`src/fleet_rlm/chat/session_context.py` projects the complete committed history into a bounded `SessionContextManifest`: `session_id`, `checkpoint_version`, `message_count`, and at most 6 recent messages truncated to 320 characters each (`TurnPreview` with ordinal and role). The full history stays behind the Session-scoped `read_session_history` tool; the manifest is the only context injected into every Signature.

## Capability preparation

`prepare_host_capabilities()` in `src/fleet_rlm/chat/capability_preparation.py` is shared by Deno and Daytona:

- It always registers the `SessionHistoryToolHost` tools on top of the environment's base tools and merges their event views.
- It resolves 0 to 4 exact Skill selections against the bundled catalog (`resolve_selected_skills`), builds a `SkillToolHost` restricted to those ids, and marks resolved Skills as preloaded.
- When the catalog is unavailable, any selection raises `InvalidSkillSelectionError`; otherwise the turn proceeds with an `EmptySkillHost` and a `skills_unavailable` `PreparationNotice`.
- `PreparedHostCapabilities` drains public `AttachmentRead`, `SkillActivated`, and `SkillLoaded` details and, on Daytona, Artifact candidates; `aclose()` closes the file host only when the environment owns it.

## Deno vs Daytona

| Aspect | Deno | Daytona |
| --- | --- | --- |
| Environment provider | `DenoRunEnvironmentProvider` (`src/fleet_rlm/chat/deno_run_environment.py`) | Daytona composition (`src/fleet_rlm/composition/daytona.py`) |
| Interpreter | `None` (DSPy default Deno/Pyodide) | Fresh interpreter per Turn on a Sandbox via Interpreter Lease |
| Sinks | `DenoRunSink`: one in-memory dict doubling as attachment and artifact sink | Workspace Volume Scope sinks |
| Result snapshot | No sink | Private commit-gated `result.json` |
| Workspace capability | `DENO_WORKSPACE_CAPABILITY` (workspace advertised unavailable) | Full workspace list/stat/read/write/append tools |
| Artifact tools | `create_artifact` / `publish_workspace_artifact` filtered out | Registered; candidates promote at commit |
| Preparation class | `DenoTurnPreparation` wraps `DefaultTurnPreparer` with the Deno provider and `_DenoCapabilityPreparer` | Daytona wires the same `DefaultTurnPreparer` with its own provider |

The Deno path still uses real `dspy.LM` models (root and sub) and the real Skill system; only durable storage is absent. `_DenoVolumeFsAdapter` exposes the async sink's underlying dict through the synchronous `VolumeBlobFs` protocol because `FileToolHost` calls it synchronously during preparation. Deno file tools close over the run id, but nothing staged survives the process.

## Entry points for modification

- Add a preparation step: `DefaultTurnPreparer.prepare()` in `src/fleet_rlm/chat/turn_preparation.py` (keep the rollback chain in the `except` block in sync).
- Change Deno behavior: `src/fleet_rlm/chat/deno_run_environment.py` (`DenoRunSink`, `_DenoCapabilityPreparer`, `DenoTurnPreparation`).
- Change context size limits: `_MAX_RECENT_PREVIEWS` and `_MAX_PREVIEW_CHARS` in `src/fleet_rlm/chat/session_context.py` (host constants, not `FLEET_*` settings).
- Change Skill/history wiring: `prepare_host_capabilities()` in `src/fleet_rlm/chat/capability_preparation.py`.

## Key source files

| File | Role |
| --- | --- |
| `src/fleet_rlm/chat/turn_preparation.py` | `DefaultTurnPreparer`, `PreparedTurn`, environment and capability protocols |
| `src/fleet_rlm/chat/capability_preparation.py` | Shared host tool/Skill preparation and public detail draining |
| `src/fleet_rlm/chat/deno_run_environment.py` | Deno sink, provider, capability preparer, `DenoTurnPreparation` |
| `src/fleet_rlm/chat/session_context.py` | Bounded `SessionContextManifest` |

## Related pages

- [Turn pipeline](systems--turn-pipeline), package overview
- [Coordination](systems--turn-pipeline--coordination), how `open()` calls preparation and classes its errors
- [Lifecycle and commit](systems--turn-pipeline--lifecycle-and-commit), how the prepared sinks are consumed at finish
- [RLM runtime](systems--rlm-runtime), the `RLMExecutionContext` consumer
- [Daytona runtime](systems--daytona-runtime), the Daytona `RunEnvironmentProvider`
