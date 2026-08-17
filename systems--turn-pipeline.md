# Turn pipeline

Active contributors: Zachary BENSALEM, Zochory

## Purpose

Every public Turn in Fleet RLM travels one fixed pipeline: an HTTP request opens a claimed Run, preparation builds an immutable execution context, a fresh DSPy RLM executes inside a Daytona sandbox, and one lifecycle call commits or settles the result. The chat package (`src/fleet_rlm/chat/`) owns this pipeline end to end. This page maps each stage to its owner so contributors can locate authority before changing behavior.

## Directory layout

```text
src/fleet_rlm/chat/
├── turn_coordinator.py        # Public facade: open, heartbeat, replay, claim-loss
├── run_execution.py           # Private execution state machine after preparation
├── run_lifecycle.py           # begin/finish, atomic commit, receipts, artifact promotion
├── run_preparation.py         # DefaultRunPreparer: ordered validation and context build
├── preparation_attempt.py     # Owned preparation task: wait, cancel, quarantine, settle
├── capability_preparation.py  # Host tools, skill resolution, execution spec
├── session_context.py         # Bounded recent-history manifest
├── turn_detail_policy.py      # RLMOutcome -> CommittedTurn normalization
├── committed_turn_events.py   # CommittedTurn -> RuntimeEvent projection
├── post_commit_memory.py      # Owned post-commit memory promotion
├── run_ownership.py           # ClaimHeartbeat, shield_cleanup, stop_heartbeat helpers
├── run_runtime_owner.py       # RunOwnership lifetime handle (P21)
├── run_cleanup.py             # Bounded detached-cleanup supervisor
├── run_claim.py               # Pure claim transition policy (transition_claim input)
├── run_authority.py           # Run-local revoke flag gating commit and tools
└── commands.py                # OpenTurnCommand validation
```

## Key abstractions

| Type / function | File | Description |
| --- | --- | --- |
| `TurnCoordinator` | `src/fleet_rlm/chat/turn_coordinator.py` | Public facade that sequences claim, preparation, execution, terminal ordering, and cleanup |
| `OpenTurnCommand` | `src/fleet_rlm/chat/commands.py` | Validated turn intent: access, session, input, `Idempotency-Key`, proposed Run id |
| `RunLifecycle` / `RunLifecycleService` | `src/fleet_rlm/chat/run_lifecycle.py` | `begin()` replay-or-claim and `finish()` commit-or-settle authority |
| `DefaultRunPreparer` | `src/fleet_rlm/chat/run_preparation.py` | Builds exactly one immutable `PreparedRun` before streaming starts |
| `RunExecutionDriver` | `src/fleet_rlm/chat/run_execution.py` | Post-preparation state machine that streams events and settles the Run |
| `RunOwnership` | `src/fleet_rlm/chat/run_runtime_owner.py` | P21 lifetime handle owning open task, stream, and one idempotent close |
| `transition_claim()` | `src/fleet_rlm/chat/run_claim.py` (policy) | Single operation both state stores use to apply typed claim commands |

## How it works

```mermaid
graph TD
    HTTP["POST /api/sessions/{id}/turns<br/>+ Idempotency-Key"] --> VAL[Route validation<br/>api/routes]
    VAL --> TC["TurnCoordinator.open()<br/>chat/turn_coordinator.py"]
    TC --> BEGIN["RunLifecycle.begin()<br/>chat/run_lifecycle.py"]
    BEGIN -->|idempotent hit| REPLAY[CommittedRunReplay<br/>project committed turn]
    BEGIN -->|new claim| PREP["DefaultRunPreparer.prepare()<br/>chat/run_preparation.py"]
    PREP --> EXEC["RunExecutionDriver + RLMRunner<br/>chat/run_execution.py, rlm/runner.py"]
    EXEC --> FINISH["RunLifecycle.finish()<br/>chat/run_lifecycle.py"]
    FINISH --> COMMIT["Atomic Turn/Run/Checkpoint commit<br/>persistence/repositories/turns.py"]
    FINISH -->|failure| SETTLE[transition_claim: FailClaim]
    COMMIT --> TERM["run.completed terminal<br/>+ coordinator cleanup"]
    SETTLE --> TERM
    REPLAY --> TERM
```

Stage ownership, in order:

1. **Validation.** Routes under `src/fleet_rlm/api/routes/` validate scope, attachments, and skill selections; `OpenTurnCommand` in `src/fleet_rlm/chat/commands.py` validates the idempotency key shape. Failures here are ordinary HTTP errors before headers.
2. **Claim.** `RunLifecycle.begin()` returns either `CommittedRunReplay` (idempotent retry of a committed Turn) or `ClaimedRun` (atomic claim, lease, heartbeat). Claim semantics live in [Run and claim domain types](primitives--runs-and-claims).
3. **Preparation.** `DefaultRunPreparer.prepare()` acquires the environment, stages attachments, and builds tools and context; see [Preparation](systems--turn-pipeline--preparation).
4. **Execution.** `RunExecutionDriver` in `src/fleet_rlm/chat/run_execution.py` drives the prepared context through `rlm/runner.py`, which constructs one fresh `dspy.RLM`; see [RLM execution runtime](systems--rlm-runtime).
5. **Commit / settle.** `RunLifecycle.finish()` validates the outcome, promotes Artifact Candidates, and commits atomically; see [Lifecycle and commit](systems--turn-pipeline--lifecycle-and-commit).
6. **Terminal and cleanup.** The driver emits exactly one terminal event (`run.completed`, `run.cancelled`, or `run.failed`), then the coordinator releases the Interpreter Lease and Sandbox resources through the P21 ownership handle; see [Run ownership](systems--turn-pipeline--ownership).

Failure boundaries are fixed: validation failures are HTTP responses, and any failure after stream open becomes closed `error` + `finish` chunks, never a late HTTP status. A failed commit advances no session history and publishes no artifact identity.

## Integration points

- HTTP entry: `POST /api/sessions/{session_id}/turns` documented in [User-facing turn behavior](features--turn-execution).
- Claim storage: `src/fleet_rlm/persistence/repositories/turns.py` implements the `_RunStateStore` protocol; see [SQL repositories and claim policy](systems--persistence).
- Execution boundary: `RunRunner` protocol consumed by `src/fleet_rlm/rlm/runner.py`.
- Observability: `turn_trace` spans wrap preparation and execution; trace ids may appear on SSE `start`/`finish` metadata.
- Related lenses: [Coordination](systems--turn-pipeline--coordination), [Idempotency claims and cancellation](features--idempotency-cancellation).

## Entry points for modification

- Changing stage order or adding a pipeline stage: start at `TurnCoordinator._open_impl` in `src/fleet_rlm/chat/turn_coordinator.py`.
- Changing what a committed Turn contains: `commit_success` in `src/fleet_rlm/chat/turn_detail_policy.py`.
- Changing claim/failure semantics: `decide_claim_transition` in `src/fleet_rlm/chat/run_claim.py` plus both state stores.
- Changing resource acquisition order or rollback: `DefaultRunPreparer.prepare` in `src/fleet_rlm/chat/run_preparation.py`.

## Key source files

| File | Role |
| --- | --- |
| `src/fleet_rlm/chat/turn_coordinator.py` | Pipeline facade and replay path |
| `src/fleet_rlm/chat/run_execution.py` | Streaming and terminal-ordering state machine |
| `src/fleet_rlm/chat/run_lifecycle.py` | Commit/settle authority |
| `src/fleet_rlm/chat/run_preparation.py` | Context and resource preparation |
| `docs/architecture.md` | Canonical runtime flow narrative |
| `src/fleet_rlm/persistence/repositories/turns.py` | Durable claim and commit operations |
