# Agent runtime

**Active contributors:** Zachary BENSALEM

Each Turn runs a fresh DSPy 3.5 `dspy.RLM` program. The Root Run can execute Python, delegate subtasks to other RLMs, or send a direct query to the configured sub-LM. Execution is scoped to one invocation; Postgres records the Run tree, and Daytona keeps Workspace files independently of Python state.

## What the RLM receives

After admitting the Root Run, the API resolves Deployment Settings and supplies the prompt, File Manifest, approved Memory facts, selected Skill instructions, and Episode History. The Session model override takes precedence over the configured root LM; delegated RLMs and direct model queries use the configured sub-LM. `WorkspaceTask` returns `answer` and `artifact_paths`.

Skill selection is a standalone decision gate, not an RLM signature output. The runner only adds Skill-selected host tools when the caller also supplies a matching implementation; the chat route does not supply a custom host-tool mapping. `spawn_agent` is registered separately. If a Compiled Program is configured, its prompt state is loaded without replacing the request's serving models. See [Optimization](systems--optimization) and [Memory](features--memory).

## Delegation and limits

| Mechanism | What happens |
| --- | --- |
| `spawn_agent(task)` | Starts a `subagent` Run with a new RLM program and Execution Context. It shares the Workspace and receives the same manifest, Memory facts, and Skill instructions, but not the Root Run's replay history or prior conversation. Returns `{answer, artifact_paths}`. |
| `llm_query(prompt)` / `llm_query_batched(prompts)` | Record an `llm_query` child without a new RLM or Python context. A batch is one child Run but uses one unit of shared budget per prompt. |
| Iterations and depth | Each RLM has a default maximum of 20 iterations. The Root Run is at depth 0; the default `spawn_agent` depth limit is 4. A Sub-LM Query can still be a child of an RLM at the depth limit. |
| Call Budget | The default is 50. Each `dspy.RLM` receives that native call ceiling; Fleet also tracks a separate tree-wide counter shared across delegation and sub-LM calls. Spawning costs one unit, and native guest LM calls reserve by requested sample count where applicable. The counter is not a cap on every model request: ordinary RLM action generation and standalone decision gates do not debit it. |
| Output | `rlm_max_output_chars` defaults to 10,000 and is passed to both DSPy and the Daytona adapter. The adapter also has separate transport limits. |

DSPy's synchronous program runs on a dedicated worker thread per RLM, so a parent waiting for a child does not tie up the executor used by synchronous host tools. The Daytona adapter bridges back to the caller's event loop. On cancellation, the runner prevents new interpreter registration, aborts the active interpreters, and waits for the DSPy worker to unwind. See [Sandboxes](systems--sandboxes).

## History and child callbacks

Episode History has two inputs. DSPy's `history` is a suffix of whole execution events, bounded by serialized character count and iteration markers. The explicit `prior_turns` input instead contains saved user/assistant text from completed Root Runs, in chronological order. Both use the same defaults (8 turns and 16,000 characters), but are trimmed independently. Neither restores Python variables. Only a successful Root Run saves updated DSPy history.

The child start callback inserts the Run and can replace the provisional ID with the database ID before the start event. The finish callback records the child's terminal status, result or error, and UI snapshot; the completion event follows that write. The runner emits domain events for actions, Python execution, and child Runs, leaving SSE encoding to the API and UI stream mapper. See [Turns](features--turns) and [Persistence](systems--persistence).

## Source map

| Path | What to look for |
| --- | --- |
| `backend/src/fleet_rlm/agent.py` | `WorkspaceTask`, `build_program`, `bound_history`, `run_workspace_task`, and `ChildCallbacks` |
| `backend/src/fleet_rlm/api.py` | `_run_turn` assembles inputs, wires child persistence, and publishes events |
| `backend/src/fleet_rlm/config.py` | Model, RLM, and history defaults |
| `backend/tests/test_phase2_engine.py` | Native RLM recursion, depth limits, child IDs, fresh contexts, and history round-trip |
| `backend/tests/test_phase3_api.py` | Chat integration, child snapshots, and disconnect cleanup |
