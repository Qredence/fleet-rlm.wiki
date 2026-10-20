# Sandbox

Active contributors: Zachary Bensalem

The sandbox subsystem is where generated Python actually runs. Fleet never executes model-written
code in the server process: every RLM or Flex program receives a `DaytonaInterpreter` that forwards
code to a Daytona sandbox and returns structured results. The package covers four concerns: owning
sandboxes and their budgets (`src/fleet_rlm/sandbox/manager.py`), adapting DSPy's `CodeInterpreter`
protocol to that manager (`src/fleet_rlm/sandbox/interpreter.py`), the host side of the execution
transport (`src/fleet_rlm/sandbox/repl.py`), and the code that runs inside the sandbox
(`src/fleet_rlm/sandbox/runtime/repl.py`).

The subsystem is 2,106 Python lines across six files. It is the boundary that makes the rest of the
runtime's trust model meaningful: credentials and host tools stay on the server, and the sandbox has
no ambient access to PostgreSQL, MLflow, or model providers.

## Directory layout

| Path | Lines | Role |
| --- | --- | --- |
| `src/fleet_rlm/sandbox/__init__.py` | 1 | Package docstring only |
| `src/fleet_rlm/sandbox/manager.py` | 1,126 | Sandbox lifecycle, child allocation, budgets, deadlines, workspace file transfer, learned notes, cleanup |
| `src/fleet_rlm/sandbox/interpreter.py` | 477 | `DaytonaInterpreter`: DSPy `CodeInterpreter`, host-tool dispatch, SUBMIT grounding guard |
| `src/fleet_rlm/sandbox/repl.py` | 176 | Host transport: preamble, contexts, marker protocol, retry policy, `ExecutionOutcomeUnknownError` |
| `src/fleet_rlm/sandbox/runtime/repl.py` | 325 | Runs in the sandbox: namespace, bounded capture, marker emission, host-call polling, Skill receipts |
| `src/fleet_rlm/sandbox/runtime/__init__.py` | 1 | Package marker |

`src/fleet_rlm/sandbox/runtime/repl.py` must stay standard-library only. It executes in the Daytona
image, not in Fleet's environment, and is concatenated after other helper code, so it also avoids
`from __future__` imports.

## Key abstractions

| Abstraction | Location | Responsibility |
| --- | --- | --- |
| `DaytonaSandboxManager` | `src/fleet_rlm/sandbox/manager.py` | One agent's sandbox: create/resume, Volume mounts, budget and deadline accounting, workspace file transfers, child allocation, teardown |
| `DaytonaInterpreter` | `src/fleet_rlm/sandbox/interpreter.py` | One Fleet namespace: `execute(code, variables)`, host-tool dispatch, `FinalOutput` for SUBMIT, ungrounded-SUBMIT check |
| `run` / `_Protocol` | `src/fleet_rlm/sandbox/repl.py` | Issue one `run_code` call, reassemble marker lines, dispatch host calls on threads, upload replies |
| `create_context` / `delete_context` | `src/fleet_rlm/sandbox/repl.py` | Prepare a Daytona `code_interpreter` context with the preamble, and clean it up |
| `preamble` | `src/fleet_rlm/sandbox/repl.py` | Cached concatenation of Skill helpers, workspace helpers, and `runtime/repl.py` |
| `_fleet_exec` / `_run` | `src/fleet_rlm/sandbox/runtime/repl.py` | Execute one payload, capture output, emit one `FLEET_RESULT` line |
| `BoundedBuffer` | `src/fleet_rlm/sandbox/runtime/repl.py` | `StringIO` capped at 100,000 characters per stream, with a truncation flag |
| `ExecutionOutcomeUnknownError` | `src/fleet_rlm/sandbox/repl.py` | The transport failed after code may have run; the Turn must not replay it |
| `SANDBOX_TRANSPORT` | `src/fleet_rlm/sandbox/manager.py` | Constant `"daytona_code_interpreter"` recorded as the transport identity |

## How it works

A Turn reaches the sandbox through DSPy. `AdaptiveFleetEngine` builds an RLM or Flex program with an
interpreter factory from `DaytonaSandboxManager.interpreter_factory`. Each `execute` call lands in
`DaytonaInterpreter`, which asks its manager for a namespace execution. The manager creates or reuses
one Daytona `code_interpreter` context per Fleet namespace and issues a single `run_code` call. The
sandbox-side runtime executes the payload, writes one result marker, and returns. The interpreter
then maps that result to a value, a `FinalOutput`, or a DSPy `CodeExecutionError`.

```mermaid
graph TD
    A[Turn in engine/turn.py] --> B[DaytonaInterpreter.execute]
    B --> C[DaytonaSandboxManager.run_namespace]
    C --> D{sandbox + context ready?}
    D -->|no| E[ensure_sandbox / create_context]
    D -->|yes| F[repl.run]
    E --> F
    F --> G[code_interpreter.run_code _fleet_exec]
    G --> H[Fleet namespace in runtime/repl.py]
    H -->|FLEET_CALL| I[host tool dispatch on interpreter]
    I -->|fs.upload_file reply| H
    H -->|FLEET_RESULT| J[_Protocol reassembles marker]
    J --> K[interpreter maps result]
    K -->|value| B
    K -->|final| L[FinalOutput to DSPy]
    K -->|error| M[CodeExecutionError]
```

The marker transport exists because Daytona sends each stdout write as its own websocket message.
Bursts of output, around 2,000 writes per second, drop the connection. The runtime therefore redirects
user stdout into a bounded buffer and reports everything in one write at the end.

Two failure paths are deliberately distinct. A remote Python error is a known result: the code failed,
the interpreter raises `CodeExecutionError`, and DSPy may correct it in a later iteration. A transport
failure is an unknown result: code may have run, so `DaytonaSandboxManager.run_namespace` cancels the
Turn, stops the root sandbox, and raises `ExecutionOutcomeUnknownError`. Nothing is replayed.

## Integration points

- **Engine.** `src/fleet_rlm/engine/programs.py` constructs RLM and Flex programs using the manager's
  interpreter factory. See [Turn pipeline](systems--engine--turn-pipeline).
- **Delegation.** `spawn_agent` and `spawn_agents` call `allocate_child` and receive a manager per
  child. See [Delegation](systems--engine--delegation).
- **Skills.** The runtime preamble installs the Skill helpers and records invocation receipts. See
  [Bundled and user Skills](systems--skills--bundled-and-user-skills).
- **Workspace and datasets.** File transfer, digests, and `WorkspaceDatasetView` bindings live on the
  manager side. See [Workspace and datasets](systems--session-and-workspace--workspace-datasets).
- **Tracing.** Every execution opens a `sandbox.exec` span, and lifecycle operations open
  `sandbox.*` spans. See [Tracing](how-to-monitor--tracing).
- **Session runtime.** A manager belongs to a Session and is shut down with it. See
  [Session lifecycle](systems--session-and-workspace--session-lifecycle).
- **Code-driven reasoning.** The reason generated Python is the work product is described in
  [Code-driven reasoning](features--code-driven-reasoning).

## Entry points for modification

| Change | Start at |
| --- | --- |
| Change sandbox creation parameters, labels, or TTL | `_ensure_sandbox` in `src/fleet_rlm/sandbox/manager.py` |
| Change Volume layout or the shared notes mount | `volume_mounts` in `src/fleet_rlm/sandbox/manager.py` and `session_volume_subpath` in `src/fleet_rlm/workspace.py` |
| Change budget accounting or categories | `consume_budget`, `reset_turn_budget`, `turn_usage` in `src/fleet_rlm/sandbox/manager.py` |
| Change a host-call tool or its validation | `DaytonaInterpreter._handle_host_call` and `_BUILTINS` in `src/fleet_rlm/sandbox/interpreter.py` |
| Change what the sandbox sees or returns | `_run` and `_make_namespace` in `src/fleet_rlm/sandbox/runtime/repl.py` |
| Change transport framing or retry policy | `src/fleet_rlm/sandbox/repl.py` |
| Change the SUBMIT grounding rule | `_figures`, `_grounded`, `_check_grounded_submit` in `src/fleet_rlm/sandbox/interpreter.py` |
| Change file-size or path rules | `src/fleet_rlm/sandbox/manager.py` workspace methods plus `src/fleet_rlm/workspace.py` |

Tests live in `tests/sandbox/`. `tests/sandbox/emulator.py` provides an in-process Daytona stand-in so
most transport behavior is exercised without live resources. `tests/sandbox/test_manager.py` covers
lifecycle, budgets, transfer quotas, and cleanup; `tests/sandbox/test_repl.py` covers framing,
isolation, timeouts, and host calls; `tests/sandbox/test_interpreter.py` covers spans, receipts, and
the grounding guard.

## Key source files

| File | Why it matters |
| --- | --- |
| `src/fleet_rlm/sandbox/manager.py` | Single owner of sandbox identity, capacity, budget, deadline, and file transfer |
| `src/fleet_rlm/sandbox/interpreter.py` | The DSPy-facing contract and the host-tool surface |
| `src/fleet_rlm/sandbox/repl.py` | The only place `run_code` is called; the transport's failure semantics |
| `src/fleet_rlm/sandbox/runtime/repl.py` | The sandbox-side protocol definition that both sides depend on |
| `tests/sandbox/emulator.py` | Reference behavior for offline transport tests |

## Related

- [Lifecycle and leases](systems--sandbox--lifecycle-and-leases)
- [Interpreter and bridge](systems--sandbox--interpreter-and-bridge)
- [Architecture](overview--architecture)
- [Turn pipeline](systems--engine--turn-pipeline)
- [Delegation](systems--engine--delegation)
- [Session lifecycle](systems--session-and-workspace--session-lifecycle)
- [Workspace and datasets](systems--session-and-workspace--workspace-datasets)
- [Bundled and user Skills](systems--skills--bundled-and-user-skills)
- [Code-driven reasoning](features--code-driven-reasoning)
- [Tracing](how-to-monitor--tracing)
