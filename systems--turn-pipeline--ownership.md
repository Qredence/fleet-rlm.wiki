# Run ownership and cleanup
Active contributors: Zachary BENSALEM, Zochory


## Purpose

Run ownership is split between the Turn orchestration stream, a local
authority fence, and bounded cleanup helpers. `TurnRuntime` owns the
claim-to-close lifecycle; `OpenedTurnStream` owns the stream handle;
`RunAuthority` gates late effects; and `RunCleanupSupervisor` retains work that
cannot settle synchronously.

## Key abstractions

| Type / function | File | Description |
| --- | --- | --- |
| `OpenedTurnStream` | `src/fleet_rlm/chat/turn_runtime.py` | Owns lazy open, iteration, and one close task. |
| `ClaimHeartbeat` | `src/fleet_rlm/chat/run_ownership.py` | Task and `lost` event for durable claim liveness. |
| `RunAuthority` | `src/fleet_rlm/chat/run_authority.py` | One-way revoke flag checked by commit and host tools. |
| `shield_cleanup()` | `src/fleet_rlm/chat/run_ownership.py` | Settles an owned awaitable despite caller cancellation. |
| `RunCleanupSupervisor` | `src/fleet_rlm/runtime/cleanup.py` | Retains detached cleanup tasks up to a bounded capacity. |
| `OwnedEffect` | `src/fleet_rlm/runtime/owned_effect.py` | Shared cancellation-resistant effect primitive. |

## How it works

`TurnRuntime.open_owned()` starts `_open_impl()` in an owned task and returns
an `OpenedTurnStream`. Its `aclose()` creates one close task and shields it
from repeated caller cancellation. If iteration never started, the stream is
primed once before calling `aclose()` so the generator's cleanup body runs.

`ClaimHeartbeat` owns the refresh task and a loss event. When the claim is
lost, `TurnRuntime` calls `RunAuthority.revoke()`. Revocation notifies
registered listeners and prevents a later commit or host-mediated mutation.
The durable store still owns the authoritative claim transition.

`RunCleanupSupervisor` accepts at most eight detached jobs by default. It keeps
strong task references, logs cleanup failures, stops accepting new work during
shutdown, and drains for at most 30 seconds. If capacity is unavailable,
callers fall back to shielded inline cleanup where the path permits it.

Prepared resources close in reverse acquisition order. The RLM stream waits
for retained worker and child ownership, then the environment release runs.
Post-commit Memory promotion remains owned until its bounded effect settles.
Cleanup errors are captured as safe failures and never become raw public
exceptions.

```mermaid
graph LR
    Claim["ClaimedRun"] --> Heartbeat["ClaimHeartbeat"]
    Claim --> Authority["RunAuthority"]
    Runtime["TurnRuntime"] --> Stream["OpenedTurnStream"]
    Stream --> Cleanup["shield_cleanup"]
    Cleanup --> Effects["OwnedEffect and provider release"]
    Effects --> Supervisor["RunCleanupSupervisor when detached"]
    Heartbeat -->|loss| Authority
    Authority -->|revoke| Fence["block commit and host effects"]
```

## Integration points

- Claim authority and receipts: [Lifecycle and commit](systems--turn-pipeline--lifecycle-and-commit).
- Provider lease cleanup: [Sandboxes and leases](systems--daytona-runtime--sandboxes-and-leases).
- RLM worker ownership: [RLM runtime](systems--rlm-runtime).
- Startup recovery and durable claim policy: [Persistence](systems--persistence).

## Entry points for modification

- Change stream close and claim-loss handoff in
  `src/fleet_rlm/chat/turn_runtime.py`.
- Change local revocation listeners in
  `src/fleet_rlm/chat/run_authority.py`.
- Change detached capacity or drain behavior in
  `src/fleet_rlm/runtime/cleanup.py`.
- Change cancellation semantics in
  `src/fleet_rlm/chat/run_ownership.py` and
  `src/fleet_rlm/runtime/owned_effect.py`.

## Key source files

| File | Role |
| --- | --- |
| `src/fleet_rlm/chat/turn_runtime.py` | Stream and Turn resource ownership |
| `src/fleet_rlm/chat/run_ownership.py` | Heartbeat and cleanup shielding |
| `src/fleet_rlm/chat/run_authority.py` | Local effect fence |
| `src/fleet_rlm/runtime/cleanup.py` | Detached cleanup supervisor |
| `src/fleet_rlm/runtime/owned_effect.py` | Cancellation-resistant effect ownership |
