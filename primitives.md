# Domain primitives
Active contributors: Zachary BENSALEM

## Purpose

These pages describe the stable values and invariants that cross Fleet's HTTP,
runtime, persistence, and storage boundaries. They intentionally describe
ownership and lifecycle semantics rather than duplicating implementation
details.

## Primitive map

| Primitive | Meaning | Detail |
| --- | --- | --- |
| Session and Turn | Durable conversation, ordered history, and one user intent | [Sessions and Turns](primitives--sessions-and-turns) |
| Run and claim | One execution attempt, ownership fencing, and settlement | [Runs and Claims](primitives--runs-and-claims) |
| Attachment and Artifact | Input identity, private candidates, and committed output | [Artifacts and Attachments](primitives--artifacts-and-attachments) |
| Skill and profile | Version-pinned instructions and explicit runtime policy | [Skills and Profiles](primitives--skills-and-profiles) |

## Cross-cutting rules

- **Workspace** is the deterministic application namespace. It owns Sessions,
  Skills, Attachments, and Artifacts; it is not a Daytona Sandbox or provider
  Volume.
- **Committed Turns are the replay source.** Live Runtime Events and SSE
  frames are projections, not durable history.
- **Runs are attempts, not conversation records.** A Run may fail, time out, or
  be cancelled without producing a successful Committed Turn.
- **Publication is commit-gated.** Artifact Candidates and successful results
  become public only after validation and Turn Commit.
- **Profiles are explicit policy.** The TOML-selected profile supplies runtime
  and model roles; ambient selector variables do not override it.

## Related system and feature pages

- [Turn pipeline](systems--turn-pipeline)
- [Lifecycle and commit](systems--turn-pipeline--lifecycle-and-commit)
- [Sessions and history](systems--sessions-history)
- [Artifacts](systems--artifacts)
- [Skills](systems--skills)
- [Configuration](systems--configuration)
- [Turn execution](features--turn-execution)
- [Idempotency and cancellation](features--idempotency-cancellation)

## Key source files

| Source | Role |
| --- | --- |
| `CONTEXT.md` | Canonical product vocabulary |
| `src/fleet_rlm/sessions/models.py` | Session, Turn input, and history values |
| `src/fleet_rlm/chat/run_lifecycle.py` | Run settlement and Turn Commit boundary |
| `src/fleet_rlm/artifacts/models.py` | Attachment/Artifact-facing metadata values |
| `src/fleet_rlm/skills/models.py` | Skill selection and discovery values |
| `src/fleet_rlm/config.py` | Explicit profile and environment policy |
