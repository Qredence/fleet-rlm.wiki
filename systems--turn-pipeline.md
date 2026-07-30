# Turn pipeline

The `chat/` package in `src/fleet_rlm/chat/` owns the entire Turn pipeline: stream orchestration, the pure claim state machine, lifecycle begin/finish, environment-specific preparation, and committed-turn replay normalization. Every `POST /api/sessions/{id}/turns` request passes through this package before any model call happens.

## Purpose

One Turn is one claimed Run on a Session. The pipeline guarantees three invariants:

- A Turn is claimed atomically and idempotently (`Idempotency-Key` replays the same `CommittedTurn` without re-executing).
- Execution emits typed `RuntimeEvent` values but the runner never emits a terminal event; the coordinator alone decides the single terminal event.
- Settlement is atomic: a successful finish commits Session history and promoted Artifacts in one transition, and a failed finish advances nothing and publishes nothing.

The pipeline is split into sub-pages because each area has distinct ownership:

- [Coordination](systems--turn-pipeline--coordination): `TurnCoordinator`, stream lifecycle, heartbeat, terminal ordering, cleanup
- [Lifecycle and commit](systems--turn-pipeline--lifecycle-and-commit): `TurnLifecycleService.finish()`, error taxonomy, atomic commit, failure settlement
- [Preparation](systems--turn-pipeline--preparation): `DefaultTurnPreparer`, capabilities, the Session context manifest, Deno vs Daytona preparation

## Directory layout

```text
src/fleet_rlm/chat/
├── turn_coordinator.py        # use case: open, prepare, execute, settle, close
├── turn_lifecycle.py          # TurnLifecycleService: begin/finish + commit policy
├── turn_claim.py              # pure claim transition policy (no I/O)
├── turn_preparation.py        # DefaultTurnPreparer + PreparedTurn
├── capability_preparation.py  # shared host tool/Skill preparation
├── deno_run_environment.py    # Deno Run environment + preparation wiring
├── session_context.py         # bounded SessionContextManifest builder
├── turn_detail_policy.py      # outcome -> CommittedTurn normalization (commit_success)
├── committed_turn_events.py   # CommittedTurn -> RuntimeEvent replay projection
├── turn_cleanup.py            # TurnCleanupSupervisor (bounded detached cleanup)
├── run_authority.py           # RunAuthority revocation flag
└── commands.py                # OpenTurnCommand entrance validation
```

## Claim state machine

`src/fleet_rlm/chat/turn_claim.py` defines a pure state machine shared by the in-memory and SQL Turn stores (`transition_claim()` in `src/fleet_rlm/persistence/repositories/turns.py`). Statuses are `running`, `settling`, `completed`, `failed`, `cancelled`, and `timeout`; failure codes are `preparation_failed`, `execution_failed`, `commit_failed`, `cancelled`, `timeout`, and `stale_claim`.

```mermaid
stateDiagram-v2
    [*] --> running: begin() atomic claim
    running --> settling: BeginSettlement (retain claim for cleanup)
    running --> failed: FailClaim
    running --> cancelled: FailClaim
    running --> timeout: FailClaim
    running --> settling: RevokeClaim (stale_claim intent)
    settling --> failed: CompleteSettlement (failed or stale_claim)
    settling --> cancelled: CompleteSettlement
    settling --> timeout: CompleteSettlement
    running --> completed: commit() succeeds
```

Key rules enforced by `decide_claim_transition()`:

- A `completed` Run can never be failed, settled, or revoked (`InvalidClaimTransitionError`).
- Heartbeats are allowed only while the durable state is `running` or `settling`.
- `settling` retains the claim so owned cleanup can finish; `CompleteSettlement` finalizes only against a settling state with an intent.
- A claim lost to another process (`stale_claim`) is classified idempotently by `RevokeClaim` and always ends in `failed` with code `stale_claim`.

## Ownership map

| Area | Owner | Responsibility |
| --- | --- | --- |
| Stream orchestration | `src/fleet_rlm/chat/turn_coordinator.py` | begin -> prepare -> execute -> single terminal event -> cleanup, heartbeat, claim-loss fencing |
| Atomic state + commit | `src/fleet_rlm/chat/turn_lifecycle.py` | `TurnLifecycleService`: validation, Artifact promotion, result snapshot, commit or failure receipts |
| Claim policy | `src/fleet_rlm/chat/turn_claim.py` | `decide_claim_transition()` pure decisions; stores perform I/O |
| Execution context build | `src/fleet_rlm/chat/turn_preparation.py` | `DefaultTurnPreparer`: environment acquire, attachment staging, capability build, `RLMExecutionContext` |
| Durable shape | `src/fleet_rlm/chat/turn_detail_policy.py` | `commit_success()` normalizes one successful `RLMOutcome` into `CommittedTurn` parts |
| Replay | `src/fleet_rlm/chat/committed_turn_events.py` | `CommittedTurnEventProjector`: replay and `live_suffix` modes |
| Detached cleanup | `src/fleet_rlm/chat/turn_cleanup.py` | `TurnCleanupSupervisor`: bounded (default 8) owned cleanup jobs |

## Turn pipeline at a glance

```mermaid
flowchart LR
    R[api/routes/turns.py] --> C[TurnCoordinator.open]
    C --> L[TurnLifecycle.begin]
    L -->|ReplayTurn| RP[replay projection]
    L -->|ExecuteTurn| P[DefaultTurnPreparer.prepare]
    P --> X[RLMRunner.stream]
    X --> CO[coordinator projection]
    CO --> F[TurnLifecycle.finish]
    F -->|success| CM[atomic commit + Artifacts]
    F -->|failure| ST[FailClaim/BeginSettlement]
    CM --> T[one terminal RuntimeEvent]
    ST --> T
    T --> CL[TurnCleanupSupervisor]
```

## Integration points

- HTTP boundary: `src/fleet_rlm/api/routes/turns.py` builds `OpenTurnCommand` and streams `OpenedTurnStream` through `src/fleet_rlm/api/sse.py` (AI SDK UI v1 chunks). Preparation failures become ordinary HTTP errors because `open()` completes claim and preparation before headers are sent.
- Execution: the coordinator only sees the `TurnRunner` protocol; the real runner is `RLMRunner` in `src/fleet_rlm/rlm/` (see [RLM runtime](systems--rlm-runtime)).
- Persistence: `_TurnStateStore` is implemented by `src/fleet_rlm/persistence/repositories/turns.py` for both the in-memory and SQL stores (see [Persistence](systems--persistence)).
- Environments: `RunEnvironmentProvider` is implemented by `DenoRunEnvironmentProvider` (`src/fleet_rlm/chat/deno_run_environment.py`) and the Daytona composition (see [Daytona runtime](systems--daytona-runtime)).
- Observability: `src/fleet_rlm/observability/turn_tracing.py` wraps prepare, settlement, claim transitions, and cleanup in fail-soft MLflow spans; tracing never changes outcomes.

## Entry points for modification

| Change | Start here |
| --- | --- |
| Change stream/terminal ordering | `src/fleet_rlm/chat/turn_coordinator.py` (`_execute_traced`, `_terminal`) |
| Add a failure code or claim command | `src/fleet_rlm/chat/turn_claim.py` plus both stores in `src/fleet_rlm/persistence/repositories/turns.py` |
| Change what commit persists | `src/fleet_rlm/chat/turn_detail_policy.py` (`commit_success`) |
| Change replay output | `src/fleet_rlm/chat/committed_turn_events.py` |
| Change preparation steps | `src/fleet_rlm/chat/turn_preparation.py` (`DefaultTurnPreparer.prepare`) |
| Change Deno vs Daytona differences | `src/fleet_rlm/chat/deno_run_environment.py` and `src/fleet_rlm/composition/daytona.py` |

## Key source files

| File | Role |
| --- | --- |
| `src/fleet_rlm/chat/turn_coordinator.py` | `TurnCoordinator`, `OpenedTurnStream`, heartbeat and claim-loss handling |
| `src/fleet_rlm/chat/turn_lifecycle.py` | `TurnLifecycleService`, `BeginTurn`/`ExecuteTurn`/`ReplayTurn`, `CommittedTurnReceipt`/`FailedRunReceipt` |
| `src/fleet_rlm/chat/turn_claim.py` | `ClaimState`, `ClaimCommand`, `decide_claim_transition()` |
| `src/fleet_rlm/chat/turn_preparation.py` | `DefaultTurnPreparer`, `PreparedTurn`, `RunEnvironment`, protocols |
| `src/fleet_rlm/chat/capability_preparation.py` | `prepare_host_capabilities()`, `PreparedHostCapabilities` |
| `src/fleet_rlm/chat/deno_run_environment.py` | Deno sink, environment provider, `DenoTurnPreparation` |
| `src/fleet_rlm/chat/session_context.py` | `build_session_context_manifest()` bounded context |
| `src/fleet_rlm/chat/turn_detail_policy.py` | `commit_success()` outcome normalization |
| `src/fleet_rlm/chat/committed_turn_events.py` | `CommittedTurnEventProjector` |
| `src/fleet_rlm/chat/turn_cleanup.py` | `TurnCleanupSupervisor` |
| `src/fleet_rlm/chat/run_authority.py` | `RunAuthority` revocation gate |
| `src/fleet_rlm/chat/commands.py` | `OpenTurnCommand` Idempotency-Key validation |

## Related pages

- [Architecture](overview--architecture), system view and Turn sequence diagram
- [RLM runtime](systems--rlm-runtime), the DSPy contract behind `TurnRunner`
- [Daytona runtime](systems--daytona-runtime), sandboxes, leases, and volumes behind the Daytona `RunEnvironment`
- [Persistence](systems--persistence), the in-memory and SQL claim stores
- [Idempotency and cancellation](features--idempotency-cancellation), the operator-facing view
- [Runs and claims](primitives--runs-and-claims), the Run and Claim domain types
