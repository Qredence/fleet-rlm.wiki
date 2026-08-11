### [Fleet RLM overview](overview)
  - [System architecture](overview--architecture)
  - [Getting started](overview--getting-started)
  - [Glossary](overview--glossary)

---

[Fleet RLM by the numbers](by-the-numbers)

---

[Fleet RLM lore](lore)

---

[Fleet RLM fun facts](fun-facts)

---

### [Contribute to Fleet RLM](how-to-contribute)
  - [Development workflow](how-to-contribute--development-workflow)
  - [Testing](how-to-contribute--testing)
  - [Debugging](how-to-contribute--debugging)
  - [Patterns and conventions](how-to-contribute--patterns-and-conventions)
  - [Tooling and generated artifacts](how-to-contribute--tooling)

---

### [Applications](applications)
  - [Backend service](applications--backend-service)
  - [Fleet CLI](applications--fleet-cli)
  - [Fleet TUI](applications--fleet-tui)
    - [Fleet TUI SSE pipeline](applications--fleet-tui--sse-pipeline)
    - [Fleet TUI rendering and state projection](applications--fleet-tui--rendering)
    - [Fleet TUI commands and operator controls](applications--fleet-tui--commands)

---

### [Systems](systems)
  - [Turn pipeline](systems--turn-pipeline)
    - [Turn coordination](systems--turn-pipeline--coordination)
    - [Run lifecycle and commit](systems--turn-pipeline--lifecycle-and-commit)
    - [Run preparation](systems--turn-pipeline--preparation)
  - [RLM runtime](systems--rlm-runtime)
    - [DSPy contract](systems--rlm-runtime--dspy-contract)
    - [Interpreter contract](systems--rlm-runtime--interpreter-contract)
    - [Runtime events and tools](systems--rlm-runtime--events-and-tools)
    - [Recursive calls](systems--rlm-runtime--recursive-calls)
  - [Daytona runtime](systems--daytona-runtime)
    - [Sandboxes, admission, and Interpreter Leases](systems--daytona-runtime--sandboxes-and-leases)
    - [Interpreter and HTTP broker](systems--daytona-runtime--interpreter-and-broker)
    - [Volumes, mounts, and Workspace state](systems--daytona-runtime--volumes-and-workspace)
    - [Provisioning, Snapshots, and diagnostics](systems--daytona-runtime--provisioning-and-snapshots)
  - [Sessions, history, and replay](systems--sessions-history)
  - [Attachments and Artifacts storage](systems--artifacts)
  - [Workspace and Project files](systems--files-workspace)
  - [Workspace memory](systems--workspace-memory)
  - [Skill catalog and progressive loading](systems--skills)
  - [Persistence and schema](systems--persistence)
  - [Runtime composition and lifespan](systems--composition)
  - [Configuration and runtime policy](systems--configuration)
  - [Observability and failure diagnostics](systems--observability)
  - [Routing, evaluation, and optimization](systems--optimization)

---

### [Features](features)
  - [Turn execution](features--turn-execution)
  - [Idempotency and cancellation](features--idempotency-cancellation)
  - [Attachment workflows](features--attachments)
  - [Artifact publication](features--artifacts-publication)
  - [Workspace file workflows](features--workspace-files)
  - [Workspace memory workflows](features--workspace-memory)
  - [Memory candidates](features--memory-candidates)
  - [Skill progressive disclosure](features--skills-progressive-disclosure)
  - [Profiles and policy](features--profiles-and-policy)
  - [MLflow tracing](features--mlflow-tracing)
  - [Live Daytona verification](features--live-verification)
  - [Native streaming](features--native-streaming)
  - [Recursive turns](features--recursive-turns)
  - [Routing evaluation](features--routing-evaluation)

---

### [Domain primitives](primitives)
  - [Sessions and turns](primitives--sessions-and-turns)
  - [Runs and claims](primitives--runs-and-claims)
  - [Artifacts and attachments](primitives--artifacts-and-attachments)
  - [Skills and profiles](primitives--skills-and-profiles)

---

### [API](api)
  - [REST endpoints](api--rest-endpoints)
  - [SSE stream](api--sse-stream)
  - [Policy and settings API](api--policy-and-settings)

---

[Deployment and release](deployment)

---

[Security and trust boundaries](security)

---

[Monitoring and diagnostics](how-to-monitor)

---

### [Background and design rationale](background)
  - [Design decisions](background--design-decisions)
  - [Engineering pitfalls](background--pitfalls)
  - [Migration context](background--migration-context)

---

### [Cleanup opportunities](cleanup-opportunities)
  - [Complexity hotspots](cleanup-opportunities--complexity-hotspots)
  - [Dependency freshness](cleanup-opportunities--dependency-freshness)
  - [TODOs and FIXMEs](cleanup-opportunities--todos-and-fixmes)

---

### [Reference map](reference)
  - [Configuration reference](reference--configuration)
  - [Data models and durable payloads](reference--data-models)
  - [Dependency reference](reference--dependencies)
