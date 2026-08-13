# Fleet RLM features
Active contributors: Zachary BENSALEM


Feature pages describe user- and operator-facing capabilities: what each capability does, then how it works. They cross-link to [systems](systems) pages for the internal building blocks and to the [API](api) contract for the exact HTTP/SSE surface.

## Turn execution

- [Turn execution](features--turn-execution): the user-facing lifecycle of one Turn: request, stream, commit, and what the operator sees.

## Idempotency and cancellation

- [Idempotency and cancellation](features--idempotency-cancellation): `Idempotency-Key`, Run Claims, replay, the cancellation API, heartbeats, and startup recovery.

## Files and storage

- [Attachments](features--attachments): durable upload, integrity verification, Run staging, and byte budgets.
- [Artifacts publication](features--artifacts-publication): private Artifact Candidate to committed Artifact, atomic publication, reads, and TUI download validation.
- [Workspace files](features--workspace-files): Session Workspace and Project tools from the user's perspective, checksum preconditions, and delete/edit semantics.

## Workspace memory

- [Workspace memory](features--workspace-memory): the durable `memory/MEMORIES.md` log, `remember`/`read_workspace_memory`/`edit_memory`/`forget` tools, and the per-Turn digest.
- [Memory candidates](features--memory-candidates): autonomous learning proposals and their post-commit best-effort promotion.

## Skills and policy

- [Skills progressive disclosure](features--skills-progressive-disclosure): the bundled Skill catalog, Cards, version-pinned selections, and progressive loading.
- [Profiles and policy](features--profiles-and-policy): runtime profiles in `config/fleet.toml`, the loopback settings API, and BYOK secrets.
- [BYOK](features--byok): bring-your-own-key, the deterministic local scope, and credential isolation.

## Observability

- [MLflow tracing](features--mlflow-tracing): fail-soft Databricks MLflow tracing and optional public `traceId` exposure.
- [Native streaming](features--native-streaming): live reasoning, code, and output projection over the SSE path.
- [Recursive turns](features--recursive-turns): the delegation ladder and isolated child RLMs.
- [Routing evaluation](features--routing-evaluation): how delegation routing is evaluated.
- [Live verification](features--live-verification): credentialed Daytona proof and durability checks.

## Overview of the Turn pipeline

The feature pages map onto the core request path. A single Turn flows through claim, preparation, execution, and commit; the pages below describe each slice from the operator's point of view. For the full component walkthrough, see [architecture](overview--architecture) and [Turn pipeline system](systems--turn-pipeline).
