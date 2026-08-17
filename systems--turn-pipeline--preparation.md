# Preparation

Active contributors: Zachary BENSALEM, Zochory

## Purpose

Preparation turns one `ClaimedRun` into exactly one immutable `PreparedRun` before a single event is streamed. `DefaultRunPreparer` in `src/fleet_rlm/chat/run_preparation.py` owns ordered validation, environment acquisition, attachment staging, bounded context building, and host Tool construction, plus reverse-order rollback of everything it acquired when any step fails. The supporting modules each own a slice: `src/fleet_rlm/chat/preparation_attempt.py` owns the task-level wait/cancel/quarantine/settle protocol, `src/fleet_rlm/chat/capability_preparation.py` builds the runtime-neutral execution spec, `src/fleet_rlm/chat/session_context.py` bounds history into a manifest, and `src/fleet_rlm/chat/turn_detail_policy.py` (used later at commit) defines what the prepared execution must ultimately produce.

## Directory layout

```text
src/fleet_rlm/chat/
├── run_preparation.py        # DefaultRunPreparer, PreparedRun, RunEnvironment, rollback
├── preparation_attempt.py    # PreparationAttempt wait/cancel/quarantine/settle
├── capability_preparation.py # prepare_host_capabilities, PreparedHostCapabilities
├── session_context.py        # build_session_context_manifest (bounded recent history)
└── turn_detail_policy.py     # Committed contract preparation output must satisfy
```

## Key abstractions

| Type / function | File | Description |
| --- | --- | --- |
| `DefaultRunPreparer` | `src/fleet_rlm/chat/run_preparation.py` | Ordered prepare implementation shared by all runtime profiles |
| `PreparedRun` | `src/fleet_rlm/chat/run_preparation.py` | Immutable execution context plus owned sinks and resources |
| `RunEnvironment` / `RunEnvironmentProvider` | `src/fleet_rlm/chat/run_preparation.py` | Acquired interpreter, attachment/artifact sinks, release callback |
| `_PreparedRunResources` | `src/fleet_rlm/chat/run_preparation.py` | Idempotent reverse-order close with a `PreparedResourcesReceipt` |
| `PreparationAttempt` | `src/fleet_rlm/chat/preparation_attempt.py` | Races preparation against heartbeat loss; quarantines late tasks |
| `prepare_host_capabilities` | `src/fleet_rlm/chat/capability_preparation.py` | Resolves skills, builds history + skill tools, returns `RLMExecutionSpec` |
| `SessionContextManifest` | `src/fleet_rlm/chat/session_context.py` | session id, checkpoint, message count, at most 6 recent 320-char previews |

## How it works

`DefaultRunPreparer.prepare()` runs a strict sequence:

1. **Cancellation pre-check.** `run.cancellation_requested()` is sampled first; persistence read failures become `RunPreparationUnavailableError`, never raw driver errors.
2. **Environment acquisition.** `RunEnvironmentProvider.acquire()` returns the interpreter plus attachment snapshot sink, artifact sink, result snapshot sink, and a `release` callback. Any failure raises `RunPreparationUnavailableError("Turn environment is unavailable")`.
3. **Attachment staging.** `RunAttachmentPreparer.prepare_run()` moves declared attachment bytes into the Run-private sandbox area with integrity metadata.
4. **Capability preparation.** Under `asyncio.timeout_at(deadline)`, a dedicated task runs `_prepare_capabilities`, which also polls cancellation every 50 ms so a cancel request interrupts skill resolution.
5. **Post-checks.** One more cancellation sample and a deadline check, then attachment context capsules are built when a context mount path exists.

On any failure, rollback runs in reverse acquisition order under `asyncio.shield`: `environment.release`, then `capabilities.aclose`, then staged attachment removal (each removal best-effort, reverse order). On success the same three callbacks become `_PreparedRunResources`, whose `aclose()` runs them once, records a `PreparedResourcesReceipt` (attempted/completed/failures), and returns the stored receipt on repeat calls.

```mermaid
graph TD
    CR[ClaimedRun] --> CANCEL{cancelled?}
    CANCEL -->|cancelled| ERR1[RunPreparationCancelledError]
    CANCEL -->|no| ENV[acquire RunEnvironment]
    ENV --> STAGE[stage attachments]
    STAGE --> CAP[prepare_host_capabilities<br/>history + skill tools + spec]
    CAP --> CHECK[cancel + deadline check]
    CHECK --> PR[PreparedRun + RLMExecutionContext]
    STAGE -.->|failure| RB[reverse rollback:<br/>release, aclose, unstage]
    CAP -.->|failure| RB
```

`prepare_host_capabilities` in `src/fleet_rlm/chat/capability_preparation.py` gives every Run environment the same tool surface: `SessionHistoryToolHost` produces the `read_session_history` tool from committed history, `resolve_selected_skills` applies the zero-to-four exact selection rule against the bundled catalog, and `SkillToolHost` gates `load_skill` to the authorized selection. An unavailable catalog degrades to history tools only, with a `skills_unavailable` preparation notice; exact selections against an unavailable catalog fail closed with `InvalidSkillSelectionError`.

`PreparationAttempt` frames the whole step for the coordinator: `wait()` races the prepare task against the heartbeat `lost` event; loss of the durable claim revokes authority, cancels and quarantines late tasks, and submits claim-loss cleanup. `cancel_and_settle()` and `settle_failure()` differ deliberately: the cancel/timeout path re-samples claim loss after cancelling and revokes authority after a finished `finish()`, while the generic-failure path trusts the one sampled `claim_lost()` check. Late-finishing preparation tasks are quarantined and drained (`drain_quarantine`) so a `PreparedRun` completed after cancellation is still closed.

Context bounds are hard-coded in `src/fleet_rlm/chat/session_context.py`: at most 6 recent previews of 320 characters each. Full committed history stays behind the `read_session_history` tool. The workspace memory tail that enters `session_context` is defensively re-bounded to `WORKSPACE_MEMORY_INJECTION_TAIL_BYTES` (4 KiB) and dropped rather than allowed to fail the Run.

## Integration points

- Environment providers are runtime-specific: Daytona composition implements `RunEnvironmentProvider` (see [Daytona runtime](systems--daytona-runtime)); private tests inject a deterministic provider.
- Execution consumes `PreparedRun.execution` through `RunRunner`; see [RLM execution runtime](systems--rlm-runtime).
- Coordinator protocol: [Coordination](systems--turn-pipeline--coordination). Committed contract: [Lifecycle and commit](systems--turn-pipeline--lifecycle-and-commit).
- Turn behavior including user-visible preparation errors: [User-facing turn behavior](features--turn-execution).

## Entry points for modification

- New acquired resource: extend `RunEnvironment` and `DefaultRunPreparer.prepare` in `src/fleet_rlm/chat/run_preparation.py`, and add its cleanup to the resources tuple in position (rollback order matters).
- New host tool for every Run: `prepare_host_capabilities` in `src/fleet_rlm/chat/capability_preparation.py` (tools plus matching `tool_event_views`).
- History bounds: `_MAX_RECENT_PREVIEWS` / `_MAX_PREVIEW_CHARS` in `src/fleet_rlm/chat/session_context.py`.
- Cancel/claim-loss semantics: `PreparationAttempt` in `src/fleet_rlm/chat/preparation_attempt.py`.

## Key source files

| File | Role |
| --- | --- |
| `src/fleet_rlm/chat/run_preparation.py` | Ordered prepare, immutable context, rollback |
| `src/fleet_rlm/chat/preparation_attempt.py` | Task ownership, quarantine, settlement |
| `src/fleet_rlm/chat/capability_preparation.py` | Execution spec and host tool construction |
| `src/fleet_rlm/chat/session_context.py` | Bounded session context manifest |
| `src/fleet_rlm/chat/turn_detail_policy.py` | Durable contract the prepared run feeds |
