# Idempotency and cancellation

Every Turn is safe to retry: an `Idempotency-Key` header makes the backend replay a committed Run instead of re-executing it, and a running Turn can be cancelled through a durable request that the runner observes. This page covers the operator-facing contract; the shared claim policy internals live in [Turn pipeline](systems--turn-pipeline).

## The idempotency contract

The `Idempotency-Key` header (1 to 128 characters) is required on `POST /api/sessions/{session_id}/turns` (`/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/api/routes/turns.py`). `TurnLifecycle.begin()` uses it to decide between two outcomes:

- If a Turn with the same key already completed, the request replays its committed `CommittedTurn` over the stream. No model runs again.
- Otherwise the backend claims a new Turn atomically. One Run exists per key.

The same key with different input (text, attachments, or Skill selections) is rejected with `409 invalid_request`/`idempotency_mismatch` from `TurnIdempotencyMismatchError` (`/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/chat/turn_lifecycle.py`). The client picks the key, so retrying the same submission after a network drop reproduces the original Run instead of duplicating it.

## Claim states as seen by the operator

Once streaming starts, the Run sits on a durable claim with states `running`, `settling`, and terminal `completed` / `failed` / `cancelled` / `timeout`, shared by the in-memory and SQL stores through one `transition_claim()` operation (`/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/chat/turn_claim.py`). If a Turn is already running for the Session, a new submission fails fast with `409 turn_in_progress`. Claims heartbeat every 10 seconds and go stale after 60 seconds by default; a stale claim resolves to `failed` with code `stale_claim`, so a crashed backend never leaves a permanently locked Session.

## Cancellation

`PUT /api/runs/{run_id}/cancellation` records a durable cancellation request (`/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/api/routes/runs.py`). The response states are:

- `requested`, the request was recorded and the runner will observe it.
- `already_requested`, a repeat of the same request; this endpoint is itself idempotent.
- `already_terminal`, the Run had already finished; nothing changes.

Cancellation is cooperative: `RLMRunner` checks the probe and terminates with `TurnCancelledError`, and the stream ends with one `run.cancelled` event reading "Turn cancelled". Session Workspace files written before cancellation survive, but the cancelled Turn commits nothing to Session history.

## Related pages

- [Turn execution](features--turn-execution)
- [REST endpoints](api--rest-endpoints)
- [Turn pipeline internals](systems--turn-pipeline)
