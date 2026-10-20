# Child delegation

Active contributors: Zachary Bensalem

Delegation lets one Turn run independent subtasks in fresh sandboxes and bring back findings and
provenanced artifacts. Fleet exposes two host tools, `spawn_agent` for one child and `spawn_agents`
for several concurrent children, and supports native DSPy sub-agents created inside a running
program.

## Purpose

A single RLM loop is good at one line of investigation. Some tasks decompose cleanly: read three
attachments, test two hypotheses, or summarize separate evidence sets. Delegation gives each part
its own sandbox, selected inputs, and bounded resources, then merges only the verified outputs.

Isolation is the point. A child does not see the session's whole workspace or another child's
files. Namespace separation alone would not be filesystem isolation, so each child gets a separate
Daytona sandbox with a distinct Volume subpath.

## The tools

| Tool | Inputs | Returns |
| --- | --- | --- |
| `spawn_agent` | `subtask`, optional `input_paths`, `allowed_tools`, `max_iters` (1-8), `max_llm_calls` (1-25) | `{findings, artifacts}`, or `{findings: "", error, artifacts: []}` |
| `spawn_agents` | `subtasks` (1-8), optional one `input_paths` list per subtask, same iteration and call limits | one result per subtask, in input order |

`spawn_agent` validates the subtask as non-empty and at most 20,000 characters. `spawn_agents`
runs each subtask through `spawn_agent` on a bounded thread pool whose worker count is
`min(len(subtasks), max_active_children)`.

The parent model is instructed to prefer `spawn_agents` for independent subtasks rather than
calling `spawn_agent` repeatedly in sequence.

## Input selection

Skills are always copied into a child. Everything else is opt-in:

- `input_paths` defaults to none, so a child starts with `skills/` and an otherwise empty workspace.
- Listed paths must be beneath `files/`, `skills/`, or `artifacts/`; a leading `/workspace/` is
  accepted because that is the form the model sees.
- At most 100 input paths may be requested, and every one must currently exist.
- Copied inputs are recorded by digest in the child receipt. When the child leaves a copied-in
  artifact unchanged, that file is not promoted back as its output.

`allowed_tools` is a Fleet tool allowlist, not a Python or network policy:

- `None` grants `spawn_agent`, so the child can delegate further within the depth and capacity
  limits.
- `["spawn_agent"]` is equivalent to the default.
- `[]` grants no Fleet tools, so the child cannot spawn further children.
- Any other name is rejected.

All generated Python still runs under Daytona's deployment policy with the same network and
filesystem rules as any other sandbox.

## Isolation and volumes

```mermaid
graph TD
    ROOT[Root sandbox session subpath] -->|owns| P[Parent workspace files, skills, memory]
    ROOT --> C1[Child A sandbox]
    ROOT --> C2[Child B sandbox]
    C1 --> V1[Volume agents/session/agentA]
    C2 --> V2[Volume agents/session/agentB]
    P -->|selected inputs copied| C1
    P -->|selected inputs copied| C2
    C1 -->|success only| A1[Parent artifacts/agentA/...]
    C2 -->|success only| A2[Parent artifacts/agentB/...]
```

Each child is a separate Daytona sandbox. With `linked_children=True`, it is linked to the session
root but mounted to its own `agents/{session_id}/{agent_id}` Volume subpath. Without linking, it
uses the session subpath. The child's workspace is not the parent's workspace.

The child interpreter is created with `owns_manager=False` for the explicit spawn path. The
explicit task owns promotion, so a failed child cannot publish staging files into its parent just
because its namespace shut down.

## Resource limits

| Limit | Default | Effect |
| --- | --- | --- |
| `max_depth` | 3 | Refuses a spawn that would exceed the child depth |
| `max_children` | 8 | Total children allocated under the root |
| `max_active_children` | 4 | Concurrent children; also the `spawn_agents` worker cap |
| `max_iters` | 8 per child | DSPy iteration limit for that child |
| `max_llm_calls` | 25 per child | DSPy query/facade limit for that child |
| Turn budget | 150 shared units | Shared across routing, generation, Skill selection, and children |
| Turn deadline | 900 seconds | Enforced for the whole tree |

Capacity limits refuse a spawn before any sandbox is created. A child that runs long consumes the
same Turn deadline as its parent, and exhausting the shared budget ends the Turn rather than
returning a partial success.

## Promotion and provenance

On success, `collect_child_artifacts` promotes the child's new `artifacts/` files into the
parent's `artifacts/{agent_id}/` tree. Promotion:

- Skips copied-in artifacts whose digest is unchanged.
- Caps the promoted output at 25 MB and 100 files.
- Writes each file through the parent manager.
- Records `path`, `sha256`, and `agent_id` in the child receipt, plus a `root_path` for nested
  children.

The parent sees bounded findings plus promoted paths and digests. A nested child's artifacts are
promoted up one level at a time, so the root receipt carries the path relative to the root.

## Failure semantics

| Failure | Result |
| --- | --- |
| Child reply cannot be parsed (`AdapterParseError`) | `{findings: "", error, artifacts: []}`; no promotion |
| Ordinary child exception inside `spawn_agents` | Same per-child failure result |
| Deadline, cancellation, or shared budget exhaustion | Re-raised; the Turn aborts |
| Capacity or depth refusal | Raised before sandbox creation |
| Invalid subtask or limit | `ValueError` before any work |

When `spawn_agent` is called directly and raises something other than a parse failure, that
exception is not converted by `spawn_agent` itself. The concurrent wrapper in `spawn_agents`
converts ordinary exceptions per child. Programs that call `spawn_agent` directly should expect
that distinction.

`turn_is_over` in `src/fleet_rlm/engine/children.py` defines the boundary: a timeout, a
`Turn cancelled` error, or a `Shared RLM budget exhausted` error ends the Turn; other failures stay
local to the child.

## Native facade children

DSPy's in-REPL facade can also construct predictors and agents inside generated code. Those
children differ from explicit spawn tools:

| Aspect | Explicit `spawn_agent` | Native facade child |
| --- | --- | --- |
| Who creates it | Host tool called by the program | Generated Python through the interpreter bridge |
| Inputs | Selected paths, skills always | Current parent's `files/` and `skills/` by compatibility policy |
| Manifest | Built from selected inputs | Rebuilt at the host bridge from accessible paths |
| Artifact promotion | On tool success, with `agent_id` tree | Only when the invocation succeeds; namespace shutdown is not success |
| Tool availability | Optional further `spawn_agent` | Whatever the program constructs |

Both paths allocate real child sandboxes and are subject to the same root limits. Native children
do not become separate persisted GEPA instruction components.

## Entry points for modification

- Change tool signatures, validation, or failure mapping in `src/fleet_rlm/engine/children.py`.
- Change capacity, depth, input copying, or promotion in `src/fleet_rlm/sandbox/manager.py`.
- Change what a child receives by default in `_allocate_child`.
- Change the child signature (`ChildTask`) in `src/fleet_rlm/engine/signatures.py`; the current
  contract is `subtask -> findings`.

## Key source files

| File | Contents |
| --- | --- |
| `src/fleet_rlm/engine/children.py` | `spawn_agent`, `spawn_agents`, `turn_is_over`, `child_failure` |
| `src/fleet_rlm/sandbox/manager.py` | Child allocation, input copy, promotion, receipts, limits |
| `src/fleet_rlm/sandbox/interpreter.py` | Native child construction and host bridge |
| `src/fleet_rlm/engine/signatures.py` | `ChildTask` |
| `src/fleet_rlm/workspace.py` | `_child_input_path` validation |
| `tests/engine/test_programs.py` | Delegation wiring through the engine with scripted models |
| `tests/lite/test_child_inputs.py` | Child input path validation |
| `tests/sandbox/test_manager.py` | Allocation, promotion, and limit tests |

## Related

- [Delegation](systems--engine--delegation)
- [Sandbox lifecycle and leases](systems--sandbox--lifecycle-and-leases)
- [Interpreter and bridge](systems--sandbox--interpreter-and-bridge)
- [Code-driven reasoning](features--code-driven-reasoning)
- [Workspace files](features--workspace-file-handling)
- [Primitives](primitives)
- [Glossary](overview--glossary)
