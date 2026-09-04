# Fleet RLM

Fleet RLM is a backend-first recursive language-model workbench. It accepts durable Sessions and Turns through FastAPI, runs a native `dspy.RLM` in a Daytona Sandbox, and streams bounded execution evidence to the maintained pi-tui terminal client.

The main path is [the architecture](overview--architecture), followed by [getting started](overview--getting-started) and the [glossary](overview--glossary). The [API reference](api) documents the public HTTP and SSE contracts.

## What the repository contains

- **FastAPI backend:** `src/fleet_rlm/app.py` builds the application and installs the route groups under `src/fleet_rlm/api/routes/`.
- **Turn orchestration:** `src/fleet_rlm/chat/` claims Runs, prepares resources, streams Runtime Events, settles outcomes, and commits durable Turns.
- **Native RLM runtime:** `src/fleet_rlm/rlm/` adapts the pinned DSPy release, manages Session-scoped RLM state, and implements bounded recursive child calls.
- **Daytona integration:** `src/fleet_rlm/daytona/` is the only package that imports the Daytona SDK. It owns Sandboxes, Interpreters, Volume mounts, leases, broker transport, and cleanup.
- **Durable domains:** `src/fleet_rlm/sessions/`, `src/fleet_rlm/workspace/`, `src/fleet_rlm/attachments/`, `src/fleet_rlm/artifacts/`, and `src/fleet_rlm/persistence/` separate conversation state, files, memory, uploaded inputs, published outputs, and database adapters.
- **Terminal client:** `tools/fleet-tui/` is a TypeScript pi-tui application. It consumes generated API types and the backend stream; it does not own model or provider state.

## A Turn in one view

```text
Client
  -> POST /api/sessions/{session_id}/turns
  -> claim and prepare a Run
  -> execute one native DSPy RLM
  -> emit Runtime Events over SSE
  -> validate and settle the result
  -> promote Artifact Candidates and commit Session History
```

`RunLifecycleService` in `src/fleet_rlm/chat/run_lifecycle.py` owns successful settlement and Turn Commit. A failed, cancelled, timed-out, or uncommitted attempt does not become committed conversation history. Workspace Memory is a separate host-mediated state channel owned by `src/fleet_rlm/workspace/memory.py`.

## Operating boundaries

Fleet uses a deterministic local User and Workspace scope. The repository does not provide caller authentication, a public provider-key API, or a general-purpose Sandbox filesystem browser. Runtime policy comes from `config/fleet.toml`; secret values are read only through the environment-variable names selected by that policy.

`src/fleet_rlm/api/sse.py` projects transport-neutral Runtime Events into the public client stream. The TUI applies the stream through its reducer in `tools/fleet-tui/src/tui/turn-reducer.ts`, so the backend remains the source of execution semantics and the TUI remains the source of presentation.

## Repository map

| Area | Start here |
| --- | --- |
| Architecture and ownership | `ARCHITECTURE.md`, `src/fleet_rlm/composition/` |
| Configuration | `config/fleet.toml`, `src/fleet_rlm/config/` |
| Public API | `src/fleet_rlm/api/`, `openapi.yaml` |
| Turn execution | `src/fleet_rlm/chat/`, `src/fleet_rlm/rlm/` |
| Daytona resources | `src/fleet_rlm/daytona/`, `src/fleet_rlm/runtime/daytona/` |
| Sessions and persistence | `src/fleet_rlm/sessions/`, `src/fleet_rlm/persistence/`, `migrations/` |
| Workspace data | `src/fleet_rlm/workspace/`, `src/fleet_rlm/attachments/`, `src/fleet_rlm/artifacts/` |
| Terminal UI | `tools/fleet-tui/README.md`, `tools/fleet-tui/src/` |
| Validation and operations | `Makefile`, `scripts/`, `tests/`, `.circleci/`, `.github/workflows/` |
