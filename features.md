# Features
Active contributors: Zachary BENSALEM

Fleet RLM is a backend-first recursive language-model workspace. Its
user-visible capabilities are organized around durable Sessions, one claimed
Turn at a time, live native execution evidence, and a terminal client that
replays only committed results.

## Capability map

| Capability | What the user sees | Deeper page |
| --- | --- | --- |
| Turn execution | A request becomes a bounded native RLM Run, then a committed answer | [Turn execution](features--turn-execution) |
| Idempotency and replay | Retrying the same key replays the committed Turn without rerunning | [Idempotency and cancellation](features--idempotency-cancellation) |
| Cancellation | One owned Run can be cancelled and leaves a bounded history tombstone | [Idempotency and cancellation](features--idempotency-cancellation) |
| Native streaming | Reasoning, code, output, Tools, Skills, usage, and answer evidence appear live | [Native streaming](features--native-streaming) |
| Profiles and policy | Explicit TOML profiles, named secret references, loopback settings editor | [Profiles and policy](features--profiles-and-policy) |
| Recursive Turns | An enabled profile can delegate bounded subproblems to isolated child RLMs | [Recursive Turns](features--recursive-turns) |

The wider API surfaces Attachments, Artifacts, Session Workspace files,
Workspace Memory, Skills, MLflow trace IDs, and a read-only Volume tree. These
features remain separated from the core live/durable Turn contracts: a
Workspace write can survive a failed Run, while an Artifact becomes public only
after successful Turn Commit.

## Product invariants

- one fresh native `dspy.RLM` per Turn;
- one caller-owned Interpreter Lease, shut down by Fleet;
- one process-local deterministic User and Workspace scope;
- one active Run claim per Session;
- one terminal Runtime Event per stream;
- committed history, not SSE frames, is the replay source;
- Artifact publication and Turn Commit are atomic from the public contract;
- public errors are closed and sanitized; and
- recursive native child depth is fixed at one.

## Source map

| Domain | Full repository-root path |
| --- | --- |
| API and SSE | `src/fleet_rlm/api/` |
| Coordination and Commit | `src/fleet_rlm/chat/` |
| Native RLM and Runtime Events | `src/fleet_rlm/rlm/` |
| Daytona execution | `src/fleet_rlm/daytona/` |
| Durable Sessions and Runs | `src/fleet_rlm/sessions/` and `src/fleet_rlm/persistence/` |
| Maintained client | `tools/fleet-tui/` |
