# Turn preparation
Active contributors: Zachary BENSALEM


## Purpose

Preparation builds exactly one complete, immutable execution context before the SSE stream delivers any Turn events. `DefaultRunPreparer.prepare()` runs an ordered sequence: cancellation probe, environment acquisition, attachment staging, capability preparation, and session-context assembly. Every failure before delivery rolls resources back in reverse order, and the returned `PreparedRun` owns those resources until `aclose()` runs them again in reverse.

The orchestration around the prepare task (cancellation, claim-loss waiting, failure settlement) lives in `PreparationAttempt`; the end-to-end flow is in [index.md](systems--turn-pipeline) and coordination is in [coordination.md](systems--turn-pipeline--coordination).

## Directory layout

```text
src/fleet_rlm/chat/
  run_preparation.py        # DefaultRunPreparer, PreparedRun, protocol types
  preparation_attempt.py    # owned wait/cancel/quarantine/settle for preparation
  capability_preparation.py # prepare_host_capabilities + PreparedHostCapabilities
  session_context.py        # build_session_context_manifest (bounded recent previews)
src/fleet_rlm/daytona/
  run_environment.py        # Daytona environment provider and live capability preparer
src/fleet_rlm/files/
  lifecycle.py              # AttachmentLifecycleService: upload/stage/rollback
  memory_models.py          # WORKSPACE_MEMORY_INJECTION_TAIL_BYTES (<= 4 KiB digest)
src/fleet_rlm/skills/
  resolver.py               # resolve_selected_skills, resolved_schema, resolved_signature
  tools.py                  # SkillToolHost
src/fleet_rlm/sessions/
  history_tools.py          # SessionHistoryToolHost: bounded read_session_history
```

## Key abstractions

| Type | File | One-line description |
| --- | --- | --- |
| `DefaultRunPreparer` | `src/fleet_rlm/chat/run_preparation.py` | Runs the ordered prepare sequence and assembles `PreparedRun` |
| `PreparedRun` | `src/fleet_rlm/chat/run_preparation.py` | Execution context, sinks, and reverse-order rollback resources |
| `_PreparedRunResources` | `src/fleet_rlm/chat/run_preparation.py` | Idempotent reverse-order cleanup guarded by a lock |
| `RunEnvironment` | `src/fleet_rlm/chat/run_preparation.py` | Interpreter, sinks, release callback, context mount path, memory store |
| `PreparationAttempt` | `src/fleet_rlm/chat/preparation_attempt.py` | Owns the prepare task through wait, cancel, quarantine, and settle |
| `PreparedHostCapabilities` | `src/fleet_rlm/chat/capability_preparation.py` | Execution spec plus skill/attachment ledgers drained to events |
| `build_session_context_manifest` | `src/fleet_rlm/chat/session_context.py` | Fixed-size manifest of message count plus up to 6 recent 320-char previews |
| `AttachmentLifecycleService` | `src/fleet_rlm/files/lifecycle.py` | Upload, authorization, integrity, and Run staging of attachments |

## How it works

```mermaid
graph TD
    A[cancellation probe] --> B[acquire environment]
    B --> C[stage attachments]
    C --> D[prepare capabilities]
    D --> E[cancellation + deadline check]
    E --> F[build RLMExecutionContext]
    F --> G[PreparedRun]
    B -->|failure| Z[reverse rollback: release, capabilities, staged]
    C -->|failure| Z
    D -->|failure| Z
    E -->|failure| Z
```

Order of operations in `DefaultRunPreparer.prepare` (`src/fleet_rlm/chat/run_preparation.py`):

1. Probe `run.cancellation_requested()`. A probe failure surfaces as `RunPreparationUnavailableError`.
2. Acquire the environment through the `RunEnvironmentProvider` under the `Turn.acquire_environment` trace span. Daytona's provider (`src/fleet_rlm/daytona/run_environment.py`) takes an interpreter lease from the Session manager (capped by `max_active_daytona_leases`), tracks the sandbox, mounts the workspace volume, and builds attachment/artifact/result-snapshot sinks plus a `child_runtime_factory` and `post_commit_memory_promotion`.
3. Stage attachments through `RunAttachmentPreparer.prepare_run`, which writes private bytes into the workspace scope before any metadata. `AttachmentLifecycleService` (`src/fleet_rlm/files/lifecycle.py`) owns upload, authorization, integrity, and this Run staging.
4. Prepare capabilities through the `CapabilityPreparer`, wrapped in `asyncio.timeout_at(deadline)` and polled against cancellation. Daytona's `_LiveCapabilityPreparer` resolves history tools and exact Skill selections and builds workspace tooling.
5. Re-check cancellation and the deadline, then assemble the context: `RLMExecutionContext` with `RunIdentity`, a `SessionView` (request text, `build_session_context_manifest`, attachment metadata, preparation notices, the bounded workspace-memory digest), the `ExecutionRuntime` (models, options, interpreter, cancellation probe, deadline), and the delegation policy.

On any failure the code builds a cleanup chain `(environment.release, capabilities.aclose, remove_staged)` and runs it in reverse under `asyncio.shield`. The success path returns a `PreparedRun` whose `_PreparedRunResources` runs the same chain in reverse exactly once.

`prepare_host_capabilities` (`src/fleet_rlm/chat/capability_preparation.py`) is environment-neutral: it builds the `SessionHistoryToolHost`, resolves zero to four exact Skill selections against the immutable bundled catalog (`resolve_selected_skills`), constructs the `RLMExecutionSpec` (skill cards, signature, instructions, explicit `dspy.Tool` objects, event views, workspace metadata), and returns `PreparedHostCapabilities`, which drains public `AttachmentRead`, `SkillActivated`, and `SkillLoaded` events for the live stream. If the catalog is unavailable, any selection fails closed with `InvalidSkillSelectionError`.

`PreparationAttempt` (`src/fleet_rlm/chat/preparation_attempt.py`) owns the prepare coroutine as task `fleet-late-preparation-cleanup` quarantine when a 1-second cancel drain does not finish it. `cancel_and_settle` handles the cancelled/timeout paths and `settle_failure` the generic-exception path; both sample claim loss before and after cancellation, submit claim-loss cleanup when the heartbeat was lost, and otherwise settle a `RunFailure` (`cancelled`, `timeout`, or `preparation_failed`) through the lifecycle.

## Integration points

- `TurnCoordinator.open()` builds a `PreparationAttempt` around `_prepare_with_trace` and refuses to open when `RunCleanupSupervisor.require_capacity()` fails (`src/fleet_rlm/chat/turn_coordinator.py`).
- The Daytona composition constructs `DefaultRunPreparer` with `models`, `RLMOptions`, the attachment preparer, the environment provider, and the capability preparer (`src/fleet_rlm/composition/daytona.py`, `build_run_preparation` in `src/fleet_rlm/daytona/run_environment.py`).
- The private test lane uses `src/fleet_rlm/composition/testing.py` with a credential-free deterministic environment.
- Staged attachment bytes are private until Turn Commit; rollback removes them through `RunAttachmentSink.remove_private`.

## Entry points for modification

- Change what a Turn receives: `src/fleet_rlm/chat/run_preparation.py` and `src/fleet_rlm/chat/capability_preparation.py`.
- Change environment acquisition or leases: `src/fleet_rlm/daytona/run_environment.py`.
- Change attachment staging: `src/fleet_rlm/files/lifecycle.py`.
- Change the bounded Session view: `src/fleet_rlm/chat/session_context.py`.

## Key source files

| File | Purpose |
| --- | --- |
| `src/fleet_rlm/chat/run_preparation.py` | Ordered prepare sequence and rollback ownership |
| `src/fleet_rlm/chat/preparation_attempt.py` | Owned wait, cancel, quarantine, and settle of preparation |
| `src/fleet_rlm/chat/capability_preparation.py` | Environment-neutral capability and Skill resolution |
| `src/fleet_rlm/daytona/run_environment.py` | Interpreter lease, volume mount, and live capability preparer |
| `src/fleet_rlm/files/lifecycle.py` | Attachment upload and Run staging |
| `src/fleet_rlm/chat/session_context.py` | Bounded Session metadata manifest |
