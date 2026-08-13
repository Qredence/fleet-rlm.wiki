# Design decisions
Active contributors: Zachary BENSALEM


This page lists the decisions that give Fleet RLM its shape. Each entry states the decision, the rationale with the files that carry it, the trade-off accepted, and where the decision lives in code. Most entries are enforced mechanically, so the rationale here matches what `scripts/check_codebase_tree.py` and the architecture invariants in `docs/agent-harness/architecture-invariants.md` check.

## 1. One fresh native `dspy.RLM` per Turn

**Decision.** Every Turn constructs a fresh native DSPy RLM and host-tool list. Interpreters are never shared across Runs or used concurrently. See `src/fleet_rlm/rlm/dspy_contract.py` and `src/fleet_rlm/chat/run_execution.py`.

**Rationale.** Under the pinned DSPy 3.3.x line, `RLM` owns one immutable `REPLHistory` per `acall`/`forward` invocation. A fresh RLM per Turn makes each unit of work self-contained and avoids cross-Turn history bleed. Completed interactions come back as `Prediction.trajectory`, which Fleet normalizes for SSE and durable observation without mutating the prediction.

**Trade-off.** Fresh construction per Turn costs startup work and drops any in-memory state between Turns. Fleet accepts that because Session continuity is handled by explicit state (Artifacts, Workspace files, Workspace Memory), not by the RLM object.

**Where it lives.** `src/fleet_rlm/rlm/dspy_contract.py`, invoked by `src/fleet_rlm/chat/run_execution.py`. See [DSPy contract](systems--rlm-runtime--dspy-contract).

## 2. Composition and lifespan dependency injection

**Decision.** `create_app()` stays minimal: it installs routers, error/OpenAPI handlers, and the static in-memory bundled Skill catalog. The FastAPI lifespan installs exactly one complete runtime inventory. Routes are translators that retrieve composed modules through aliases.

**Rationale.** Keeping `create_app()` thin and letting lifespan own one validated `RuntimeInventory` means production (`src/fleet_rlm/composition/daytona.py`) and the private test composition (`src/fleet_rlm/composition/testing.py`) can install different adapters behind the same interfaces. Routes never construct stores, engines, LMs, or provider clients.

**Trade-off.** The indirection makes a route's concrete dependencies less obvious at first read. The payoff is that injection is explicit and testable, and a route cannot accidentally leak a provider object.

**Where it lives.** `src/fleet_rlm/app.py`, `src/fleet_rlm/composition/inventory.py`, and the aliases in `src/fleet_rlm/api/dependencies.py`. See [Composition](systems--composition).

## 3. Exclusive Daytona SDK boundary

**Decision.** Daytona SDK imports are confined to `src/fleet_rlm/daytona/`. No other module may import the SDK. The AST check in `scripts/check_codebase_tree.py` rejects any `daytona` import outside that package and also rejects routes that bypass injected modules to reach `fleet_rlm.persistence` or `fleet_rlm.daytona`.

**Rationale.** A single boundary keeps provider errors normalized in one place (`src/fleet_rlm/daytona/errors.py`) and prevents the SDK from leaking into routes or public events. Raw provider calls and exceptions never cross into routes.

**Trade-off.** Code outside `daytona/` must go through domain interfaces, which adds layers. The mechanical check makes it hard to accidentally widen the boundary.

**Where it lives.** `scripts/check_codebase_tree.py`; the boundary itself is `src/fleet_rlm/daytona/`.

## 4. Fail-closed philosophy

**Decision.** Public error messages are closed and sanitized. Provider failures return fixed public text, never raw `str(exc)`, stack traces, or credentials. Request-schema and composition-readiness failures answer pre-header HTTP errors (422/503), while claim, ownership, and preparation failures after the stream opens become closed `error` + `finish` chunks.

**Rationale.** Credentials and provider internals must not reach clients. This is a security and operational invariant: `src/fleet_rlm/api/errors.py` and the Daytona error normalization in `src/fleet_rlm/daytona/errors.py` own the closed message set.

**Trade-off.** Clients get less diagnostic detail. Fleet compensates with server-side logs and tracing.

**Where it lives.** `src/fleet_rlm/api/errors.py`, `src/fleet_rlm/daytona/errors.py`. See [Composition](systems--composition).

## 5. Idempotency and Run Claims with a pure transition policy

**Decision.** `POST /api/sessions/{session_id}/turns` requires an `Idempotency-Key`. Run ownership is tracked as Claims, and both the in-memory and SQL stores share one pure `transition_claim()` operation and the same decision policy.

**Rationale.** Idempotent Turns and a single claim policy keep test and production behavior identical. The pure policy lives in `src/fleet_rlm/chat/run_claim.py` (`decide_claim_transition`), and the adapters apply it behind facades in `src/fleet_rlm/persistence/repositories/turns.py`.

**Trade-off.** Claim state adds a durable lifecycle that must be settled on every terminal path. The pure-policy split keeps the rules testable without a database.

**Where it lives.** `src/fleet_rlm/chat/run_claim.py` and `src/fleet_rlm/persistence/repositories/run_claim_decisions.py`. See [Runs and claims](primitives--runs-and-claims) and [Idempotency and cancellation](features--idempotency-cancellation).

## 6. Atomic Turn Commit as the only Artifact publication boundary

**Decision.** Artifact Candidates remain private until verified bytes reach durable paths and the atomic Turn Commit succeeds. `RunLifecycle.finish()` owns result snapshots, Artifact promotion, and the atomic commit. A failed commit advances no Session history and publishes no Artifact identity.

**Rationale.** `CommittedTurn` is the only replay source. Bytes precede metadata: on success the SQL store writes the user and assistant rows plus Artifact rows in one transaction. A failed commit can leave GC-eligible orphan bytes but never a public success claim.

**Trade-off.** Publication is all-or-nothing, which makes the commit path strict. That strictness is what guarantees the client never sees an artifact for a Turn that did not commit.

**Where it lives.** `src/fleet_rlm/chat/run_lifecycle.py`. See [Turn pipeline](systems--turn-pipeline) and [Artifacts publication](features--artifacts-publication).

## 7. Workspace Memory as immediate durable state

**Decision.** Workspace Memory is separate workspace-wide state, not Session History. It is the `memory/MEMORIES.md` log (migrated from a legacy root `MEMORIES.md` on first open) and becomes durable immediately, independently of Turn Commit, so it survives failed Turns and Sandbox replacement.

**Rationale.** Memory is a cross-Turn learning surface that must outlive any single Run. Keeping it separate from committed Session History lets records persist even when a Turn fails or is cancelled.

**Trade-off.** There are now two kinds of durable state with different durability guarantees. The distinction is documented as an invariant rather than blurred.

**Where it lives.** `src/fleet_rlm/daytona/workspace_memory.py`, `src/fleet_rlm/files/memory_*.py`. See [Workspace memory](features--workspace-memory).

## 8. Bounded memory digest in `session_context`

**Decision.** Each Turn receives a bounded, tolerant `workspace_memory tail` digest (at most 4 KiB, on whole-record boundaries) of relevant plus newest records inside its `session_context`. Full history stays behind the read/list/search Tools.

**Rationale.** The model should see recent, query-relevant memory without a Tool call, but the context budget must stay bounded. The digest is injected by `src/fleet_rlm/chat/session_context.py` and `src/fleet_rlm/files/memory_tools.py`.

**Trade-off.** The digest is a projection, so it can miss context that the read Tools would return. Reads remain the authoritative path for deep queries.

**Where it lives.** `src/fleet_rlm/chat/session_context.py`. See [Workspace memory](features--workspace-memory).

## 9. Progressive Skill disclosure with an immutable bundled catalog

**Decision.** Skills are versioned instruction/resource packages resolved against an immutable bundled catalog. Unrestricted Turns discover the full catalog; exactly pinned Turns discover only their authorized set. Skill bodies and resources load progressively, and bundled Skills never register host tools.

**Rationale.** Skills steer guidance only; they never gate which host executables exist. The catalog is built once by `src/fleet_rlm/skills/catalog.py` (`build_bundled_skill_catalog`), and runtime execution uses an explicit `RLMExecutionSpec` with host-owned `dspy.Tool` objects.

**Trade-off.** Progressive disclosure means an unrestricted Turn sees only Cards at first and loads full bodies on invocation. This saves tokens but adds a load step.

**Where it lives.** `src/fleet_rlm/skills/`. See [Skills progressive disclosure](features--skills-progressive-disclosure).

## 10. The delegation ladder with atomic budget reservation

**Decision.** The Root follows a bounded delegation ladder: Python for deterministic work, native `llm_query`/`llm_query_batched` for semantic work, `rlm_query` for one iterative subproblem, and Root-only `rlm_query_batched` for ordered independent child RLMs. Recursive children stay one native level deep.

**Rationale.** Width is controlled at a fixed native depth. `RecursiveRLMExecutor` in `src/fleet_rlm/rlm/recursive_calls.py` reserves the shared call budget atomically under a lock, copies child runtimes, and gives each child a fresh Sandbox lease. `RLM_NATIVE_CHILD_DEPTH = 1` is a product invariant.

**Trade-off.** Deeper recursion and unbounded fan-out are deliberately disallowed. The constraint keeps resource use predictable.

**Where it lives.** `src/fleet_rlm/rlm/recursive_calls.py`, `src/fleet_rlm/rlm/`. See [Turn pipeline](systems--turn-pipeline).

## 11. Fail-soft MLflow tracing

**Decision.** Databricks MLflow tracing is fail-soft engineering observability controlled by the selected TOML profile. It opens a `fleet_turn` root span on live Turns, and when policy enables exposure, `traceId` appears only as optional `messageMetadata` on existing `start`/`finish` chunks, never as a new RuntimeEvent kind.

**Rationale.** Tracing must never change Turn outcomes. `src/fleet_rlm/observability/` owns configuration, sanitation, and Turn spans.

**Trade-off.** Fail-soft tracing can silently not trace if the backend is unavailable. That is acceptable because tracing is diagnostic, not operational.

**Where it lives.** `src/fleet_rlm/observability/`. See [Observability](systems--observability).

## 12. Strict exact pins

**Decision.** FastAPI is pinned exactly (`fastapi[standard]==0.141.1`), Daytona is pinned exactly (`daytona==0.202.0`), and DSPy is pinned to the 3.3.x line (`dspy>=3.3.0,<3.4`). `rlm.dspy_contract` runs `assert_dspy_version()` to reject other lines.

**Rationale.** DSPy 3.3.x provides the native RLM and SandboxSerializable contracts Fleet relies on. The exact FastAPI and Daytona pins freeze the contract Fleet is validated against. See `pyproject.toml`.

**Trade-off.** Version upgrades are deliberate, gated changes rather than automatic. That is the point: a native RLM contract is not something to move under a moving dependency.

**Where it lives.** `pyproject.toml`, enforced at runtime by `src/fleet_rlm/rlm/dspy_contract.py`.

## 13. Deterministic private test composition

**Decision.** `src/fleet_rlm/composition/testing.py` installs a credential-free deterministic composition with in-memory sinks and a `TestingRLM` that never calls a provider. It is a private runtime, not a public fallback profile.

**Rationale.** Tests need deterministic behavior without network or credentials. The testing composition installs `TestingRunEnvironmentProvider`, `TestingRunSink`, and a keyword-only `_TestingRLM` through `install_testing_composition`.

**Trade-off.** Tests do not exercise the real Daytona path. Live behavior is covered separately by opt-in `tests/live/backend/` tests and the live MVP proof.

**Where it lives.** `src/fleet_rlm/composition/testing.py`.

## 14. Local BYOK scope without auth headers

**Decision.** The local API uses one deterministic process-local User and Workspace scope and accepts no Authorization or synthetic identity headers. Only the loopback client may reach the settings surface.

**Rationale.** Bring-your-own-key operation trusts the local process, so there is no need for identity headers. `src/fleet_rlm/api/local_scope.py` owns the local scope, and `src/fleet_rlm/api/dependencies.py` (`require_loopback_client`) rejects forwarded headers.

**Trade-off.** The API is not multi-tenant by itself. Multi-tenancy and hosted auth were removed rather than kept.

**Where it lives.** `src/fleet_rlm/api/local_scope.py`.

## 15. No `/api/v1`, WebSocket, or legacy surfaces

**Decision.** There is no `/api/v1`, no WebSocket execution, no dual-serve, no legacy top-level chat, and no optimization/evaluation API. The only public transport is AI SDK UI v1 over SSE (`src/fleet_rlm/api/sse.py`).

**Rationale.** These surfaces were removed to narrow the contract. Keeping one transport means one validation path and one generated client contract.

**Trade-off.** Anything that previously used those surfaces must migrate. The trade was accepted to reduce surface area.

**Where it lives.** Enforced by convention and the empty `src/fleet_rlm/api/routers/optimization` and `src/fleet_rlm/api/routers/ws` directories. See [Migration context](background--migration-context).
