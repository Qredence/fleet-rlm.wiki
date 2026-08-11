# Design decisions

This page states current rationale. The dated implementation history is in
[migration context](background--migration-context) and [lore](lore).

## Native DSPy is the execution contract

Fleet runs one fresh native `dspy.RLM` per Turn instead of wrapping a second
recursive protocol around DSPy. This keeps constructor, trajectory, history,
iteration limits, and final prediction behavior aligned with the pinned DSPy
3.3.x contract. Fleet-specific adaptation is isolated in
`src/fleet_rlm/rlm/dspy_contract.py`, `src/fleet_rlm/rlm/dspy_interpreter_contract.py`,
and `src/fleet_rlm/rlm/runner.py`.

## Daytona is a boundary, not an application-wide dependency

Daytona owns sandbox execution, interpreter leases, and Workspace Volumes.
SDK imports stay in `src/fleet_rlm/daytona/`. The rest of the backend consumes
protocols and composed modules, which permits credential-free deterministic
tests without pretending that the test runtime is a public profile.

## Composition happens in lifespan

`src/fleet_rlm/app.py` installs the application shell, while
`src/fleet_rlm/composition/` creates and validates the `RuntimeInventory` during
FastAPI lifespan. This makes startup readiness, disposal, and ownership
explicit. `src/fleet_rlm/composition/testing.py` can replace the inventory
without changing route code.

## Live and durable output use separate contracts

Runtime Events are optimized for live evidence and are projected to typed SSE
chunks by `src/fleet_rlm/api/sse.py`. Committed Turns use semantic
`AssistantPart` values in `src/fleet_rlm/sessions/assistant_parts.py`. Keeping
these schemas separate prevents a transient transport frame from becoming an
accidental persistence format while still allowing live and replay projections
to converge in the TUI.

## Run owns execution state; TurnCoordinator owns stream settlement

Runs carry claims, heartbeats, cancellation, and cleanup state. Run lifecycle
code owns validation, candidate promotion, and atomic Turn commit. The
coordinator owns terminal ordering and stream cleanup. This division prevents a
late claim revocation or stream race from publishing a result after a committed
terminal state.

## Workspace state is not history

Session History is committed conversation. Session Workspace files, Artifacts,
Attachments, and Workspace Memory are separate durable Volume state. This
separation lets a Turn read or update working material without silently
rewriting conversational history, and lets candidate memory be promoted only
after a successful commit.

## Configuration is explicit and secret-safe

`config/fleet.toml` selects the policy profile and names the environment
variables that may provide endpoints or secrets. Ambient selectors are ignored,
and API errors are sanitized. This makes a deployment reviewable while keeping
provider credentials out of requests and user-visible failures.
