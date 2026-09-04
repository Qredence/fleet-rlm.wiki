# Systems
Active contributors: Zachary BENSALEM, Zochory

Implementation-level pages for the backend's structural subsystems under `src/fleet_rlm/`. Systems pages own implementation detail; capability narratives live under [features](features), and shared domain types live under [primitives](primitives).

## Subsystems

| Page | Description |
| --- | --- |
| [Turn pipeline](turn-pipeline/index.md) | Claim, preparation, native execution handoff, settlement, replay, and cleanup in `src/fleet_rlm/chat/`. |
| [RLM runtime](rlm-runtime/index.md) | DSPy program construction, per-Turn bindings, events, results, Session runtime reuse, and recursive calls in `src/fleet_rlm/rlm/`. |
| [Daytona runtime](daytona-runtime/index.md) | The exclusive provider boundary for Sandboxes, Interpreters, leases, broker transport, Volumes, and Workspace Agent operations. |
| [Sessions and history](systems--sessions-history) | Durable Session records, committed Turn history, replay projections, and history tools in `src/fleet_rlm/sessions/`. |
| [Persistence](systems--persistence) | SQLAlchemy models, repositories, claim transitions, recovery, and Alembic-owned schema in `src/fleet_rlm/persistence/`. |
| [Attachments](systems--attachments) | Upload, checksum, authorization, staging, and RLM-facing Attachment tools in `src/fleet_rlm/attachments/`. |
| [Artifacts](systems--artifacts) | Private candidates, commit-gated promotion, metadata catalogs, and verified reads in `src/fleet_rlm/artifacts/`. |
| [Files workspace](systems--files-workspace) | Workspace files, Projects, URL sources, paths, and storage ports in `src/fleet_rlm/workspace/`. |
| [Workspace memory](systems--workspace-memory) | Record parsing, explicit memory tools, bounded injection, and promotion reconciliation in `src/fleet_rlm/workspace/memory.py`. |
| [Skills](systems--skills) | Bundled manifests, catalog, exact selection, progressive loading, and custom signatures in `src/fleet_rlm/skills/`. |
| [Composition](systems--composition) | Runtime inventory wiring, live Daytona installation, testing composition, recovery, and shutdown. |
| [Configuration](systems--configuration) | Strict TOML policy resolution, environment references, and policy editing in `src/fleet_rlm/config/`. |
| [Observability](systems--observability) | MLflow, PostHog, callback projection, and sanitized diagnostics in `src/fleet_rlm/observability/`. |
| [Optimization](systems--optimization) | Routing evidence, datasets, GEPA development smoke runs, and evaluation support in `src/fleet_rlm/optimization/`. |

## Shared runtime contracts

`src/fleet_rlm/runtime/` is intentionally covered by the Turn and RLM pages rather than split into a duplicate subsystem page. Its `RLMExecutionSpec`, `RLMExecutionContext`, `RunIntegrityLedger`, `ToolProgressGuard`, `RLMWorkerHandle`, `OwnedEffect`, and cleanup helpers are provider-neutral contracts consumed by those systems. The root support modules `src/fleet_rlm/json_types.py`, `src/fleet_rlm/paths.py`, `src/fleet_rlm/result_snapshot.py`, `src/fleet_rlm/snapshot_contract.py`, and `src/fleet_rlm/tool_events.py` are likewise small shared contracts documented where their values cross a boundary.
