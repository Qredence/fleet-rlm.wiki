# Delegation

Active contributors: Zachary Bensalem

Delegation lets a Turn split independent work across child agents. Each child is a fresh `dspy.RLM`
in its own Daytona sandbox, running on the metered sub model under the root Turn's deadline and
shared budget. `ChildAgents` in `src/fleet_rlm/engine/children.py` exposes two host tools,
`spawn_agent` and `spawn_agents`; generated Python in the sandbox calls them through the host bridge,
so the tools execute on the server.

## Purpose

Delegation exists for breadth: several independent investigations, each with its own sandbox and
context, returning bounded findings and promoted artifacts. It is not a way to escape the Turn
budget or deadline. Child failures are reported to the parent; only deadline, cancellation, and
shared-budget exhaustion end the Turn.

## Directory layout

```text
src/fleet_rlm/engine/children.py        tools, child RLM construction, failure shapes, concurrency
src/fleet_rlm/engine/signatures.py      ChildTask signature
src/fleet_rlm/sandbox/manager.py        child allocation, input copy, capacity, promotion, journal
src/fleet_rlm/sandbox/interpreter.py    interpreter factory and host tool dispatch
src/fleet_rlm/sandbox/runtime/repl.py   sandbox-side call bridge
```

## Key abstractions

| Abstraction | Code | Role |
| --- | --- | --- |
| `ChildAgents` | `src/fleet_rlm/engine/children.py` | Binds delegation tools to the manager and metered sub model |
| `spawn_agent` | `src/fleet_rlm/engine/children.py` | Run one child with selected inputs and bounded limits |
| `spawn_agents` | `src/fleet_rlm/engine/children.py` | Run independent children concurrently, results in order |
| `ChildTask` | `src/fleet_rlm/engine/signatures.py` | `subtask -> findings` signature |
| `turn_is_over` | `src/fleet_rlm/engine/children.py` | Classifies deadline, cancellation, and budget exhaustion |
| `_allocate_child` | `src/fleet_rlm/sandbox/manager.py` | Capacity check, input copy, receipts, provisioning |
| `collect_child_artifacts` | `src/fleet_rlm/sandbox/manager.py` | Promote only new child artifacts with provenance |
| Allocation journal | `src/fleet_rlm/sandbox/manager.py` | Local record for expired-allocation reconciliation |

## spawn_agent

```text
spawn_agent(
    subtask: str,
    input_paths: list[str] | None = None,
    allowed_tools: list[str] | None = None,
    max_iters: int = 8,
    max_llm_calls: int = 25,
) -> dict
```

Validation happens before any sandbox is created:

- `subtask` must be non-empty and at most 20,000 characters.
- `max_iters` must be an `int` from 1 to 8; booleans are rejected.
- `max_llm_calls` must be an `int` from 1 to 25.
- `allowed_tools` must be a list containing only `"spawn_agent"`. `None` means `["spawn_agent"]`;
  `[]` disables further Fleet delegation.
- `input_paths`, when given, may name `files/`, `skills/`, or earlier `artifacts/` paths. At most 100
  paths. Every path must exist in the parent workspace and must resolve to a valid relative path.

On success the tool returns:

```python
{"findings": str, "artifacts": list[dict]}
```

Each artifact entry carries `path`, `sha256`, and `agent_id`.

### Input selection

Explicit spawn calls pass `input_paths or []` to the interpreter factory. An empty list means the
child receives the Session's `skills/` and no `files/` or `artifacts/` unless they are listed. Skills
are copied but not receipted as task inputs. Selected inputs are read from the parent workspace,
digest-receipted only after the whole batch lands in the child, and subject to the transfer quota.

This differs from native facade-created children, described below, which copy the parent's `files/`
and `skills/` by default.

### Child construction

`spawn_agent` builds a `dspy.RLM` over `ChildTask` with:

- the approved delegation tools (`spawn_agent` when enabled),
- a fresh interpreter factory bound to the selected inputs,
- `sub_lm` set to the metered sub model,
- `max_iters` and `max_llm_calls` from the call.

The child runs inside `dspy.context(lm=..., disable_history=True, adapter=FleetRLMChatAdapter())`.
The first interpreter created has `owns_manager = False`, so the explicit spawn call owns cleanup and
promotion; the interpreter cannot publish the child's staging files by shutting its manager down.

### Output staging and promotion

A child writes into its own sandbox and Volume subpath. Nothing is visible to the parent until the
child succeeds and `collect_child_artifacts` runs:

1. List the child workspace.
2. Read each `artifacts/` file and compare its digest with the receipted input copy.
3. Skip unchanged copied-in artifacts; they belong to the parent, not the child.
4. Enforce the promotion quota: at most 100 files and 25 MB total.
5. Write each new file to `artifacts/<agent-id>/<relative path>` in the parent.
6. Record the promoted path, digest, and agent id.
7. For a nested child, prefix each ancestor agent id so the root receipt carries a `root_path`.
8. Mark the receipt `succeeded`, emit `agent_result`.

Promoted artifact paths therefore identify the producing agent. A failed child promotes nothing.
Ordinary child failure leaves the parent Turn running.

## spawn_agents

`spawn_agents(subtasks, input_paths=None, max_iters=8, max_llm_calls=25)` runs up to 8 independent
subtasks concurrently:

- `subtasks` must be a list of 1 to 8 strings.
- `input_paths`, when given, must contain one path list per subtask.
- The worker count is `min(len(subtasks), sandbox_mgr.root.max_active_children)`.
- Each child gets a copy of the caller's context, preserving DSPy callbacks, the active manager, and
  the MLflow parent span.
- Results are returned in submission order, one per subtask.
- If a future raises a terminal error, the remaining futures are cancelled and the error is
  re-raised.

`spawn_agents` calls `spawn_agent` for each item and catches ordinary exceptions per child, returning
`{findings: "", error, artifacts: []}`. A terminal error is re-raised. Prefer `spawn_agents` when
subtasks do not depend on each other; sequential `spawn_agent` calls serialize the work.

## Limits

| Limit | Default | Enforced in |
| --- | --- | --- |
| Agent depth | 3 | `_allocate_child` checks `depth >= max_depth` |
| Total child sandboxes per Turn | 8 | `_allocate_child` checks root `_allocations >= max_children` |
| Concurrent active children | 4 | `_allocate_child` checks `len(root._children) >= max_active_children` |
| Subtasks per `spawn_agents` call | 8 | `spawn_agents` argument validation |
| Child iterations | 8 | `spawn_agent` argument validation |
| Child query/facade calls | 25 | `spawn_agent` argument validation |
| Child input paths | 100 | `_allocate_child` argument validation |
| Promoted files | 100 | `collect_child_artifacts` |
| Promoted bytes | 25 MB | `collect_child_artifacts` |
| Shared Turn LLM calls | 150 | `src/fleet_rlm/sandbox/manager.py` budget ledger |
| Turn deadline | 900 s | Deadline watchdog and `check_turn` |

Capacity is checked under the root budget lock before any sandbox is created. The error text is
explicit (`Agent recursion depth exhausted`, `Child sandbox capacity exhausted; spawn refused to
avoid a wait cycle`) so a parent can report the refusal rather than wait for a slot.

`max_llm_calls` is DSPy's query and facade limit for the child. The shared Turn ledger also meters
actions across the whole agent tree, so a child cannot spend the root's budget without accounting.

## Sandbox shape

Each child is a `DaytonaSandboxManager` with:

- `parent` set to the allocating manager, and `depth` one greater,
- `linked_children` inherited from the root (default `true`),
- the same API key, organization, volume, snapshot, and auto-stop interval,
- its own Volume subpath `agents/{session_id}/{agent_id}` mounted at `/workspace`,
- `ephemeral=True`, `auto_delete_interval=0`, `ttl_minutes=30`,
- `linked_sandbox` set to the root sandbox id when linking is enabled.

A linked child is stopped by the provider when the root stops. A child workspace is cleared before
deletion. The root sandbox uses a 120-minute TTL.

Namespaces alone are not filesystem isolation. Isolation comes from the distinct Volume subpath and
from the host enforcing depth, child counts, budget, and remote stop.

## Failure shapes

| Situation | Result |
| --- | --- |
| Child returns normally | `{findings, artifacts}` with promoted paths |
| Unparseable child reply (`AdapterParseError`) | `{findings: "", error, artifacts: []}` |
| Ordinary exception inside `spawn_agents` child | `{findings: "", error, artifacts: []}` |
| Ordinary exception in a direct `spawn_agent` call | Propagates to the calling generated Python as a tool error |
| Deadline (`TimeoutError`) | Ends the Turn |
| Cancellation (`Turn cancelled`) | Ends the Turn |
| Shared budget exhausted | Ends the Turn |
| Invalid arguments or capacity refusal | Raises before sandbox creation |

`child_failure` formats the error as `child agent failed (<Type>): <first 500 chars>`. Findings are
truncated to 20,000 characters. A failed child's sandbox is shut down in `finally`; it does not leave
the parent waiting.

## Allocation journal and TTL reconciliation

Before creating a sandbox, the manager writes `.fleet/allocations/<agent_id>.json` with the agent id,
session id, sandbox id, status (`requested` then `ready`), and `expires_at` set to the Turn timeout
plus 120 seconds.

On root provisioning for the same session, `reconcile_allocations` scans that directory and, for
records that belong to the session and are past `expires_at`, lists sandboxes by the labels
`fleet_session` and `fleet_agent` and deletes the matches. It never deletes an unknown resource;
matching is by explicit labels. The journal record is removed after confirmed deletion.

The local journal can be lost with the process. Provider TTL covers that case: child sandboxes
expire after 30 minutes, roots after 120 minutes. Ambiguous creation is not retried blindly; the
manager lists by labels and refuses a duplicate create when the outcome is uncertain.

## Native children versus explicit spawn

There are two ways a child agent can appear:

- **Native facade-created child**: DSPy's in-REPL facade constructs a nested RLM. Its interpreter
  factory receives no explicit input list, so `_allocate_child` copies the current parent's `files/`
  and `skills/` (not artifacts or memory). Its `workspace_manifest` is rebuilt at the host bridge
  from permitted inputs, so it does not advertise root-only artifacts. Namespace shutdown is not
  evidence of success; only a successful invocation promotes staged artifacts.
- **Explicit Fleet spawn**: `spawn_agent` or `spawn_agents` selects inputs, controls tools, returns
  structured findings, and provides receipts. It is intended for parallel investigations and
  artifact-producing subtasks.

Host-mediated predictors keep their original inputs; they are not children in the sandbox sense.

## allowed_tools is not a sandbox policy

`allowed_tools` controls which Fleet host tools the child may call. It does not restrict Python
imports, filesystem access, or network egress. All generated Python still runs under Daytona's
deployment policy. `allowed_tools=[]` disables further Fleet delegation only; the child can still
execute code in its sandbox.

## Delegation sequence

```mermaid
sequenceDiagram
    participant Parent as Parent RLM/Flex
    participant Tool as spawn_agent
    participant Root as Root manager
    participant Child as Child sandbox
    participant Store as Parent workspace

    Parent->>Tool: spawn_agent(subtask, input_paths, limits)
    Tool->>Tool: validate arguments and tools
    Tool->>Root: allocate child (depth, counts, budget)
    Root->>Child: provision sandbox and copy inputs
    Root-->>Tool: digest receipts
    Tool->>Child: run child RLM
    Child-->>Tool: findings
    Tool->>Child: collect new artifacts
    Tool->>Store: promote artifacts/<agent-id>/...
    Tool-->>Parent: findings + artifacts
    Tool->>Child: shutdown
```

## Key source files

| File | Contents |
| --- | --- |
| `src/fleet_rlm/engine/children.py` | `ChildAgents`, `spawn_agent`, `spawn_agents`, failure mapping |
| `src/fleet_rlm/engine/signatures.py` | `ChildTask` |
| `src/fleet_rlm/sandbox/manager.py` | Child allocation, input copy, capacity, promotion, receipts, journal |
| `src/fleet_rlm/sandbox/interpreter.py` | Interpreter creation and host tool dispatch |
| `src/fleet_rlm/sandbox/runtime/repl.py` | Sandbox-side `FLEET_CALL` bridge |
| `src/fleet_rlm/bundled_skills/delegation/SKILL.md` | Bundled guidance for choosing delegation |
| `tests/lite/test_child_inputs.py` | Input selection and child copy behavior |
| `tests/lite/test_dspy_contracts.py` | Native child interpreter contracts |
| `tests/engine/test_programs.py` | Engine-level delegation and fallback behavior |

## Related

- [Engine](systems--engine)
- [Turn pipeline](systems--engine--turn-pipeline)
- [Routing and programs](systems--engine--routing-and-programs)
- [Child delegation](features--child-delegation)
- [Sandbox](systems--sandbox)
- [Sandbox lifecycle and leases](systems--sandbox--lifecycle-and-leases)
- [Interpreter and bridge](systems--sandbox--interpreter-and-bridge)
- [Skills](systems--skills)
- [Configuration](reference--configuration)
