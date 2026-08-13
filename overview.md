# Fleet RLM overview
Active contributors: Zachary BENSALEM

Fleet RLM is an RLM-native backend from Qredence: a FastAPI service that runs one fresh native `dspy.RLM` (Recursive Language Model / REPL code agent) per Turn inside Daytona sandboxes, backed by workspace-scoped durable volumes and a SQLAlchemy/Alembic persistence layer. The only maintained client is a TypeScript pi-tui terminal application under `tools/fleet-tui/`; there is no web frontend.

The project is a backend-first workspace for adaptive recursive language model execution. Operators talk to the backend through the terminal client: start a Session, send a Turn, and watch the RLM reason, run Python code in a sandboxed interpreter, use host tools (files, memory, skills), and submit a final answer. Every Turn is idempotent, cancellable, and committed atomically; every artifact and workspace file is durable across sandbox replacement.

## Who this is for

- **Operators** who want to run an RLM agent loop against their own LLM credentials (BYOK) and Daytona sandboxes.
- **Backend engineers** working on the Turn pipeline, the DSPy contract, Daytona integration, or persistence.
- **Client engineers** maintaining the pi-tui terminal client and its SSE contract.

## Quick links

- [Architecture](overview--architecture): system components and the Turn data flow
- [Getting started](overview--getting-started): install, configure, run
- [Glossary](overview--glossary): domain vocabulary
- [How to contribute](how-to-contribute): working in this codebase
- [Applications](applications): backend, CLI, and terminal client
- [Systems](systems): internal building blocks
- [Features](features): cross-cutting capabilities
- [API](api): HTTP/SSE contract
- [Reference](reference): configuration, data models, dependencies

## Key facts

- Backend: `src/fleet_rlm/` (173 Python files), FastAPI 0.141.1, DSPy 3.3.x pinned, daytona SDK 0.202.0
- Client: `tools/fleet-tui/`, pi-tui 0.84.0, Node >= 22.19, pnpm
- Policy: `config/fleet.toml` selects the runtime profile (`daytona-recursive` by default)
- Validation: `make check` plus generated-contract sync (`make api-sync`)
- Status: 0.7.0, Beta, MIT license
