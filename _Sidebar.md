### [Fleet RLM overview](overview)
  - [Architecture](overview--architecture)
  - [Getting started](overview--getting-started)
  - [Glossary](overview--glossary)

---

[By the numbers](by-the-numbers)

---

[Lore](lore)

---

[Fun facts](fun-facts)

---

### [How to contribute](how-to-contribute)
  - [Development workflow](how-to-contribute--development-workflow)
  - [Testing](how-to-contribute--testing)
  - [Debugging](how-to-contribute--debugging)
  - [Patterns and conventions](how-to-contribute--patterns-and-conventions)
  - [Tooling](how-to-contribute--tooling)

---

### [Applications](applications)
  - [Backend service](applications--backend-service)
  - [Fleet CLI](applications--fleet-cli)
  - [Fleet TUI](applications--fleet-tui)
    - [SSE pipeline](applications--fleet-tui--sse-pipeline)
    - [Rendering](applications--fleet-tui--rendering)
    - [Commands](applications--fleet-tui--commands)

---

### [Fleet RLM systems](systems)
  - [Turn pipeline](systems--turn-pipeline)
    - [Turn coordination](systems--turn-pipeline--coordination)
    - [Lifecycle and commit](systems--turn-pipeline--lifecycle-and-commit)
    - [Turn preparation](systems--turn-pipeline--preparation)
  - [RLM runtime](systems--rlm-runtime)
    - [DSPy 3.3.x contract](systems--rlm-runtime--dspy-contract)
    - [Interpreter contract](systems--rlm-runtime--interpreter-contract)
    - [Events and tools](systems--rlm-runtime--events-and-tools)
    - [Recursive calls](systems--rlm-runtime--recursive-calls)
  - [Daytona runtime](systems--daytona-runtime)
    - [Sandboxes and leases](systems--daytona-runtime--sandboxes-and-leases)
    - [Interpreter and broker](systems--daytona-runtime--interpreter-and-broker)
    - [Volumes and workspace](systems--daytona-runtime--volumes-and-workspace)
    - [Provisioning and snapshots](systems--daytona-runtime--provisioning-and-snapshots)
  - [Sessions and history](systems--sessions-history)
  - [Artifacts](systems--artifacts)
  - [Files and workspace](systems--files-workspace)
  - [Workspace memory](systems--workspace-memory)
  - [Skills](systems--skills)
  - [Persistence](systems--persistence)
  - [Composition](systems--composition)
  - [Configuration](systems--configuration)
  - [Observability](systems--observability)
  - [Optimization](systems--optimization)

---

### [Fleet RLM features](features)
  - [Turn execution](features--turn-execution)
  - [Idempotency and cancellation](features--idempotency-cancellation)
  - [Attachments](features--attachments)
  - [Artifacts publication](features--artifacts-publication)
  - [Workspace files](features--workspace-files)
  - [Workspace memory](features--workspace-memory)
  - [Memory candidates](features--memory-candidates)
  - [Skills progressive disclosure](features--skills-progressive-disclosure)
  - [Profiles and policy](features--profiles-and-policy)
  - [MLflow tracing](features--mlflow-tracing)
  - [Live verification](features--live-verification)
  - [Native streaming](features--native-streaming)
  - [Recursive turns](features--recursive-turns)
  - [Routing evaluation](features--routing-evaluation)
  - [Bring your own key](features--byok)

---

### [Primitives](primitives)
  - [Sessions and turns](primitives--sessions-and-turns)
  - [Runs and claims](primitives--runs-and-claims)
  - [Artifacts and attachments](primitives--artifacts-and-attachments)
  - [Skills and profiles](primitives--skills-and-profiles)
  - [Runtime events](primitives--runtime-events)

---

### [Fleet-RLM API](api)
  - [REST endpoints](api--rest-endpoints)
  - [SSE stream](api--sse-stream)
  - [Settings and policy](api--policy-and-settings)

---

[Deployment](deployment)

---

[Security](security)

---

[How to monitor](how-to-monitor)

---

### [Background](background)
  - [Design decisions](background--design-decisions)
  - [Pitfalls](background--pitfalls)
  - [Migration context](background--migration-context)

---

### [Cleanup opportunities](cleanup-opportunities)
  - [Dead ends: empty source directories](cleanup-opportunities--dead-ends)
  - [TODOs and fixmes](cleanup-opportunities--todos-and-fixmes)
  - [Complexity hotspots](cleanup-opportunities--complexity-hotspots)
  - [Dependency freshness](cleanup-opportunities--dependency-freshness)

---

### [Reference](reference)
  - [Configuration](reference--configuration)
  - [Data models](reference--data-models)
  - [Dependencies](reference--dependencies)
