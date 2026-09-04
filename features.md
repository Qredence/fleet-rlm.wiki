# Features
Active contributors: Zachary BENSALEM, Zochory

Feature pages describe user-facing, cross-cutting capabilities of Fleet RLM.
Each page traces one capability across the API, runtime, persistence, and TUI
layers, then links to the owning systems page for implementation detail.

| Page | Description |
| --- | --- |
| [Turn execution](features--turn-execution) | What one `POST /api/sessions/{id}/turns` does end to end: claim, preparation, one fresh `dspy.RLM` in a Daytona sandbox, SSE streaming, commit, terminal. |
| [Idempotency and cancellation](features--idempotency-cancellation) | The required `Idempotency-Key` header, atomic Run claim and replay, heartbeats, stale detection, and durable cancellation via `PUT /api/runs/{run_id}/cancellation`. |
| [Attachments](features--attachments) | Durable upload flow with bytes-before-metadata ordering, integrity checks, a 10 MiB cap, and per-Run staging into the sandbox. |
| [Artifact publication](features--artifacts-publication) | Candidate staging during a Run, verified-bytes promotion at Turn Commit, and public reads and verified downloads of committed Artifacts. |
| [Workspace files](features--workspace-files) | Session Workspace tools for reading, writing, editing, and deleting files under the Workspace Volume scope. |
| [Workspace memory](features--workspace-memory) | The shared `memory/MEMORIES.md` log: read, remember, search, edit, and forget with versioned record ids. |
| [Memory candidates](features--memory-candidates) | Crash-recoverable promotion of candidate memories through the durable outbox after Turn Commit. |
| [Skills progressive disclosure](features--skills-progressive-disclosure) | The bundled Skill catalog, exact selection, and bounded progressive loading of instructions and resources. |
| [Profiles and policy](features--profiles-and-policy) | Required TOML profiles in `config/fleet.toml`, secret scoping, and the loopback-only settings API. |
| [MLflow tracing](features--mlflow-tracing) | Fail-soft Databricks MLflow tracing of turns with optional `traceId` exposure on SSE metadata. |
| [Live verification](features--live-verification) | Opt-in Daytona live proof tests and the `live_daytona_verify.py` MVP verifier gated by `FLEET_LIVE=1`. |
| [Native streaming](features--native-streaming) | Live per-iteration RLM reasoning, tool, code, and output evidence projected over the AI SDK UI v1 SSE stream. |
| [Canonical events](features--canonical-events) | The closed 20-kind runtime event vocabulary shared by live SSE, durable reload, and the TUI reducer. |
| [Recursive turns](features--recursive-turns) | Bounded child RLM delegation: `rlm_query` and ordered `rlm_query_batched` under a fixed native depth of one. |
| [Routing evaluation](features--routing-evaluation) | Offline routing evaluation comparing model-tier settings against benchmark expectations. |
| [BYOK](features--byok) | Bring-your-own-key provider configuration: flat LLM profiles and no server-held provider secrets for API users. |
