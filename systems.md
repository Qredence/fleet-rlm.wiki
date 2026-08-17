# Systems

Implementation-level pages for the backend's structural subsystems under `src/fleet_rlm/`.
Systems pages own implementation detail; capability narratives live under
[features](features) and shared domain types under [primitives](primitives).

| Page | Description |
|---|---|
| [Turn pipeline](turn-pipeline/index.md) | Turn claim, preparation, execution, settlement, and cleanup orchestration in `chat/`. |
| [RLM runtime](rlm-runtime/index.md) | Fresh per-Turn `dspy.RLM` construction, interpreter contract, recursion, and trajectory projection in `rlm/`. |
| [Daytona runtime](daytona-runtime/index.md) | The exclusive provider SDK boundary: sandboxes, leases, tool broker, Workspace agent, volumes, and provisioning. |
| [Sessions and history](systems--sessions-history) | Session catalog, Committed Turn replay, `AssistantPart` vocabulary, and bounded `read_session_history`. |
| [Artifacts](systems--artifacts) | Artifact candidates, promotion inside Turn Commit, and the commit-gated reader. |
| [Files workspace](systems--files-workspace) | Attachments, Session Workspace tools, project roots, URL fetch, and volume path projection. |
| [Workspace memory](systems--workspace-memory) | The `memory/MEMORIES.md` log, id conventions, and read/write tools. |
| [Skills](systems--skills) | The bundled five-Skill catalog, manifests, progressive disclosure tools, and the `data-analysis` Signature seam. |
| [Persistence](systems--persistence) | SQLAlchemy schema, Alembic-strict database checks, and repository facades including the P23 Memory promotion outbox. |
| [Composition](systems--composition) | Runtime inventory wiring: Daytona production, private deterministic testing, and the startup validation gate. |
| [Configuration](systems--configuration) | TOML-profile Settings resolution from `config/fleet.toml`, env-var naming rules, and the loopback settings API. |
| [Observability](systems--observability) | Fail-soft Databricks MLflow tracing, sanitized diagnostics, and PostHog product analytics. |
| [Optimization](systems--optimization) | The offline GEPA signature-optimization lane under `optimization/` and `scripts/optimize/`. |
