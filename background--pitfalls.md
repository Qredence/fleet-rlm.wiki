# Engineering pitfalls

These are recurring failure modes, not hypothetical style warnings. The
implementation and tests named below are the current guardrails.

## Transport replay is not persistence

SSE chunks can be duplicated, corrected, or observed before commit. Storing
them as the durable answer would make replay depend on timing. Keep projection
in `src/fleet_rlm/api/sse.py` and durable semantic parts in
`src/fleet_rlm/sessions/assistant_parts.py`.

## Stream terminal ordering races with claims

A heartbeat loss, cancellation, or claim revocation can race a successful
commit. `src/fleet_rlm/chat/turn_coordinator.py` must settle the stream only
after `src/fleet_rlm/chat/run_lifecycle.py` has established the committed
terminal result. Tests in `tests/unit/backend/test_turn_coordinator_failures.py`
and `tests/unit/backend/test_turn_lifecycle.py` protect this ordering.

## TOCTOU applies to Volume files

Stat-then-read and stat-then-write operations can observe a different file or
inode on a provider-backed Volume. Workspace helpers revalidate identity and
use expected SHA-256 values where applicable. The relevant boundaries are
`src/fleet_rlm/daytona/workspace_fs.py`,
`src/fleet_rlm/daytona/workspace_agent.py`, and
`src/fleet_rlm/files/workspace_tools.py`.

## WORM-like providers do not behave like local disks

Some Volume backends reject atomic `os.replace`, directory recreation, or a
file-only cleanup assumption. The Volume implementation therefore has a
non-atomic overwrite fallback and residue-free recreation paths. Do not
replace those with local-filesystem shortcuts without running
`tests/unit/backend/files/test_workspace_fs.py`.

## Stale claims are not proof of failure

A stale heartbeat can be detected while the worker is finishing. Claim and
liveness policy belongs behind the persistence helpers, not in route handlers.
Commit wins over racing claim revocation; inspect
`src/fleet_rlm/persistence/` and the Run pipeline tests before changing it.

## Generated contracts drift easily

`openapi.yaml` and `tools/fleet-tui/src/generated/openapi.ts` are generated.
Hand edits hide API drift. Change the source schema, run `make api-sync`, then
run `make api-check` and the TUI contract lane.

## Provider details must not cross the API boundary

Raw exception strings can contain endpoints, credentials, or Daytona internals.
Use the sanitized error helpers in `src/fleet_rlm/api/errors.py` and the
startup diagnostics boundary instead of exposing `str(exc)` from a route.

## Recursive execution needs ownership

Each child RLM needs a bounded depth and a distinct interpreter lease. The
caller owns the interpreter positionally, while Fleet or the child lease owns
shutdown. Changes in `src/fleet_rlm/rlm/runner.py` or
`src/fleet_rlm/daytona/recursive_child_runtime.py` should preserve those
ownership rules.
