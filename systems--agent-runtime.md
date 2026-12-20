# Agent runtime

Active contributors: Zachary Bensalem

The agent runtime turns one admitted chat turn into a recursive `dspy.RLM` execution. It stages the workspace, routes Skills and memories, runs the root program on a worker thread against a Daytona interpreter, delegates child runs under shared budgets, and maps domain events to AI SDK frames. Durable state and locking belong to [Persistence](systems--persistence); the sandbox itself is described in [Sandboxes](systems--sandboxes).

## Purpose

A turn is admitted once per session and executed by `TurnExecution` in `backend/src/fleet_rlm/http/turn.py`. That object hands the actual model loop to `backend/src/fleet_rlm/agent.py` and `backend/src/fleet_rlm/rlm.py`, which build a `WorkspaceTask` signature and a native `dspy.RLM` program. `backend/src/fleet_rlm/tools.py` defines the domain events and host tools the program can call, `backend/src/fleet_rlm/ui_stream.py` converts events into the AI SDK v1 frame stream, and `backend/src/fleet_rlm/dispatch.py` recognizes one bounded offline task that runs under explicit model-call budgets.

## Directory layout

| Path | Role |
| --- | --- |
| `backend/src/fleet_rlm/http/chat.py` | Admission, turn permit, SSE delivery, trace routes |
| `backend/src/fleet_rlm/http/turn.py` | `TurnExecution`: prepare, route, invoke, publish, commit |
| `backend/src/fleet_rlm/http/turn_common.py` | `Turn` state, `_finish_root`, failure messages, permit release |
| `backend/src/fleet_rlm/http/turn_context.py` | Skill routing, memory retrieval, dispatch selection, consolidation |
| `backend/src/fleet_rlm/http/turn_workspace.py` | Sandbox acquire, workspace hydrate, artifacts, project tools |
| `backend/src/fleet_rlm/http/models.py` | Effective settings mapping and model resolution |
| `backend/src/fleet_rlm/agent.py` | `Workspace`, `WorkspaceInputs`, `_Run`, child delegation |
| `backend/src/fleet_rlm/rlm.py` | `WorkspaceTask`, `build_program`, `WorkspaceAdapter`, history, budgets |
| `backend/src/fleet_rlm/tools.py` | `RunEvent` types, `ChildCallbacks`, `WebProgress`, tool binding |
| `backend/src/fleet_rlm/dispatch.py`, `backend/src/fleet_rlm/dispatch_solver.py` | Bounded dispatch detection, budgets, solver source |
| `backend/src/fleet_rlm/ui_stream.py` | `UiPartAccumulator`, `UiStream`, `ActivityStream` |
| `backend/src/fleet_rlm/activity.py` | `RunActivity` rows and model call callbacks |
| `backend/src/fleet_rlm/tracing.py` | MLflow capture scopes and tolerant span recording |

## Key abstractions

| Abstraction | Where | Role |
| --- | --- | --- |
| `TurnExecution` | `backend/src/fleet_rlm/http/turn.py` | One turn's staged pipeline and its state machine |
| `Turn` | `backend/src/fleet_rlm/http/turn_common.py` | Admission-time state: run id, deadline, permit, frozen project policy |
| `Workspace` | `backend/src/fleet_rlm/agent.py` | Shared turn context for root and every child run |
| `_Run` | `backend/src/fleet_rlm/agent.py` | One node of the run tree with its own interpreter and action capture |
| `WorkspaceTask` | `backend/src/fleet_rlm/rlm.py` | `dspy.Signature` with six inputs and two outputs |
| `WorkspaceAdapter` | `backend/src/fleet_rlm/rlm.py` | Action adapter: JSON mode for one model, XML fallback with correction |
| `DelegationBudget` | `backend/src/fleet_rlm/rlm.py` | Thread-safe shared call and depth guard across the run tree |
| `ModelCallBudget` | `backend/src/fleet_rlm/dispatch.py` | Per-turn cap on model calls for the bounded dispatch path |
| `RunEvent` | `backend/src/fleet_rlm/tools.py` | Domain event union emitted by the runtime |
| `ChildCallbacks` | `backend/src/fleet_rlm/tools.py` | Persistence hooks for child run start and finish |
| `UiStream` | `backend/src/fleet_rlm/ui_stream.py` | AI SDK frame builder with nested child snapshots |

## How it works

### Admission and preparation

`chat` in `backend/src/fleet_rlm/http/chat.py` resolves the latest user text, validates pinned Skills, and calls `_prepare_turn`. That dependency waits for `runtime.turn_semaphore` through `_acquire_turn_permit` with a 15-second admission timeout; a disconnect returns 499, an exhausted wait returns 503. `_admit_root` validates selected project file versions and calls `store.acquire_root_run`. A `TurnConflictError` triggers one `reap_stale_runs` attempt before returning 409. Project policy from the session's project is checked inside the admission lock through `_project_skills`, confining the turn to the allowlist and adding default pins.

`TurnExecution.execute` in `backend/src/fleet_rlm/http/turn.py` runs under `asyncio.timeout_at(turn.deadline)` and an `AsyncExitStack`:

1. `prepare` resolves effective settings with `_effective_settings` and `opt_runner.resolve_active_artifacts`, then loads prior turns with `store.get_session_prior_turns`. It retains long inline documents as objects, acquires or reuses the session's Daytona sandbox with `_chat_sandbox`, and hydrates workspace files with `_hydrate_workspace`. `_select_dispatch` decides whether this is a bounded dispatch request; if so it creates a `ModelCallBudget`.
2. `stage_and_route` stages selected project versions through `ProjectFiles.stage_selected` (verified in Daytona), routes Skills with `_route_turn_skills`, retrieves memories with `_retrieve_turn_memories`, and builds the file manifest and known-file map.
3. `invoke` resolves the primary and sub models with `_interactive_models`, constructs `agent.Workspace`, and awaits `agent.run_workspace_task`.
4. `publish` stages new artifacts to object storage, stops `ActivityStream`, snapshots the root UI parts, emits updated file frames, the turn-details frame, and the final result frame.

`finalize` (always run in `finally`) stops activity, builds interruption frames when the turn did not complete, and calls `commit`. `commit` persists through `_finish_root` and buffers terminal frames; when persistence fails or is rejected, the buffered answer is discarded and a failure transcript is stored instead. After `finalize`, the workspace sandbox is retired if it was marked for cleanup, object cleanup runs, tracing attributes are recorded, and the turn permit is released. Only a committed completed turn schedules `_consolidate` as a background task.

### Recursive RLM loop

`run_workspace_task` in `backend/src/fleet_rlm/agent.py` creates the root `_Run` and calls `run()`. `_Run.run` emits `RunStartedEvent("workspace")`, runs `self.invoke` on a dedicated single-thread `ThreadPoolExecutor` with `copy_context().run`, and shields the worker. `invoke` enters `dspy.context(lm=workspace.root_lm, interpreter_factory=self, adapter=workspace.adapter)`, builds the program, attaches `web_progress`, registers the `_ActionCapture` callback on `program.generate_action`, and calls `invoke_workspace`.

`build_program` in `backend/src/fleet_rlm/rlm.py` constructs `dspy.RLM(WorkspaceTask, max_iters=settings.rlm_max_iters, max_llm_calls=settings.rlm_max_llm_calls, max_output_chars=settings.rlm_max_output_chars, sub_lm=..., tools=..., history_processor=bound_history)`. When an optimized state or path is present it loads it, then rebinds runtime interpreter instructions, strips and re-adds tool docs, removes the Markdown-fence request from the `code` field description, and appends submission guidance with `apply_submission_guidance`.

DSPy drives the loop: each iteration produces an action prediction with `reasoning` and `code`; the code runs in the interpreter; the observation and event are appended to the turn's history. `WorkspaceAdapter` handles formatting. For `openai-chat:deepseek/deepseek-v4.1-flash` it asks for JSON object mode and parses each returned cell with `ast.parse` before execution. Otherwise it uses the XML adapter. If parsing fails before any progress was emitted, it retries once with the corrective XML adapter (`_correction`) and records `fleet.rlm.corrective_xml_retry` on the active span.

Sub-LM batching is exposed through DSPy's `llm_query` and `llm_query_batched` tools. In `_Run.observe_tool`, both calls are counted by `DelegationBudget.observe`: a batched call reserves the list length while a single query reserves one. The call runs as a child record of kind `llm_query`, with the prompt truncated to `rlm_max_output_chars`, and batch items that report `[ERROR]` from the provider are replaced with `[ERROR] Model query failed` before returning to the sandbox. Child `llm_query` runs are executed through `_Run.child`, which emits `SubagentStartedEvent`, `RunStartedEvent("llm_query")`, `RunResultEvent`, and the matching completion or failure event.

### Delegation and budgets

`Workspace.__post_init__` creates one `DelegationBudget(settings.rlm_max_llm_calls)` shared by the whole tree. `spawn_agent` is a host tool bound by `tools.delegation_tool`, and the interpreter's `CALL_TOOL` path intercepts it directly into `_Run.delegate`. `delegate` calls `DelegationBudget.child(self.depth, rlm_max_depth, telemetry)`, which raises `CodeExecutionError("Maximum spawn_agent depth reached")` at the limit, reserves one call, increments `telemetry.child_rlms`, and records the maximum depth. Every child runs with a fresh interpreter, a new run id, and the same `Workspace` and budgets. `Workspace.delegation.reserve` raises when the shared call budget is exhausted.

`ModelCallBudget` is separate and used only for a dispatch turn. It allows three total model calls across the roles `skill` (1), `action` (2), `submodel` (0), `memory_gate` (1), and `memory_distill` (1). `budgeted_model` wraps the root and sub models in `_BudgetedModel`, which claims before each call and forwards to the real LM so adapter capabilities and native spans stay intact. Skill routing is confined to `scientific-computing`, memory consolidation checks `budget.allows("memory_gate")`, and an exhaustion that reaches the turn surfaces as `ModelBudgetExceeded` in `_turn_failure_message`.

### Execution context isolation

`_Run.__call__` returns an interpreter from `workspace.interpreter_factory(on_execution=self.observe_execution, on_tool=self.observe_tool)` and registers it in `self.interpreters` under a lock. Each run keeps its own `executions` counter, action capture, and interpreter list, so a parent and its children do not share Python state. `make_interpreter_factory` in `backend/src/fleet_rlm/interpreter/code.py` binds the turn deadline, output limit, and startup observer, and injects dispatch worker arguments when a dispatch request is active. On cancellation, `_Run.run` marks itself cancelled, aborts every registered interpreter, waits for the worker to finish, and raises an `ExceptionGroup` if abort fails. A parent blocks on its interpreter while a child runs; the dedicated executor per run keeps that chain independent of the shared executor used by synchronous host tools.

### Tool bindings

`invoke` passes `host_tools=load_host_tools(...)` for selected Skills, `session_tools` from `_session_tools` plus project tools from `ProjectFiles.tools()`, and `callbacks=tools.ChildCallbacks(...)`. In `Workspace.__post_init__`, `tools.bind(selection.allowed_tools, host_tools)` turns only the Skill-allowed host tools into `dspy.Tool` objects and rejects name mismatches. `_Run.invoke` merges `workspace.tools_for_run`, `tools.delegation_tool(self.delegate)`, and — for the root only — `workspace.session_tools`. Host tools are loaded from bundled Skill code only; installed Skill directories are treated as data. Session tools are `list_saved_results`, `open_saved_result`, and `open_prior_user_message`; at depth 0 their `CALL_TOOL` dispatch runs on the caller loop because they share the caller's database pool and Daytona client.

`tools.bind` also drives web budgets. `WebProgress` observes `web_search` and `web_open` calls driven by the bundled web-research Skill tool. Its allowance comes from that Skill's shipped code (`backend/skills/web-research/scripts/host_tools.py`), which returns `budget`, `allowance_exhausted`, or `repeat_open_suppressed` in the tool value. `WebProgress.invoke` emits a `WebCallEvent` before and after the call, tags opened pages with a short `page_id`, and keeps a snapshot of the last eight pages. `WebProgress.attach` appends that snapshot to the action signature on each history trim, so web state survives DSPy's history window.

### DSPy callbacks and activity

`_ActionCapture` (`BaseCallback`) records the native DSPy action on `on_module_end`, including the activity row id bound by `RunActivity.bind_prediction`. `_Run.observe_execution` takes that action, calls `validate_action(code)` when a validator is configured (the dispatch path), runs the cell with a stdout progress callback, writes code and results to the activity row, and emits `PythonExecStartedEvent`, `PythonExecProgressEvent`, `PythonExecCompletedEvent`, or `PythonExecFailedEvent`.

`RunActivity` in `backend/src/fleet_rlm/activity.py` stores bounded, redacted rows. `_observe_workspace` enters `activity.models("primary", submodel=sub_lm)` at depth 0 and protects selected Skill bodies as secrets. `_ModelActivity` adds `predict`, `model`, and `output_parse` rows with signature, inputs, outputs, token counts, and adapter errors. Rows are shared across the worker thread through a lock and wake the event loop with `call_soon_threadsafe`. `UiStream` maps the event stream to AI SDK v1 chunks, retains the matching message parts, and folds any child frame into a preliminary `tool-output-available` update on the parent's `subagent` part. `ActivityStream` delivers live activity rows and, on close, returns unsent updates for the terminal transcript. `TurnExecution.emit` suppresses the root `RunResultEvent` until artifact commit and drops Python progress frames when the queue is full.

### Event streaming to the browser

`chat` starts `_run_turn` with `asyncio.create_task(..., context=Context())` and owns a queue of size one. `_run_turn` wraps execution in `capture` and a root `fleet.turn` span when MLflow is configured and not pending; otherwise it runs under `without_tracing`. The HTTP handler polls the queue, yields `ServerSentEvent` frames with id `{run_id}:{seq}`, and when the worker finishes yields the terminal frames and a raw `[DONE]` line. `TurnExecution.send_frame` queues frames during execution and appends them to `terminal_frames` once `failure_parts` is set, so frames published after artifact staging wait for the Postgres commit. `record_outcome` writes `fleet.rlm.*` counters, `fleet.outcome`, and `fleet.error.stage` on the trace.

### Bounded dispatch path

`parse_dispatch_request` in `backend/src/fleet_rlm/dispatch.py` returns a `DispatchRequest` only for a complete normalized match of its prompt pattern within 4000 characters. `_select_dispatch` additionally requires no project, no files, no prior turns, and no pinned Skills outside `scientific-computing`. `action_options` then supplies a plain `dspy.XMLAdapter(use_native_function_calling=True)` and `validate_dispatch_action`, which requires an AST-equivalent `SUBMIT(*solve_dispatch(dispatch_inputs))` action and rejects anything else with `CodeExecutionError`. `make_interpreter_factory` prepends `dispatch.bootstrap()` (the source of `backend/src/fleet_rlm/dispatch_solver.py` plus the validated inputs tuple) to the worker, and the interpreter advertises `DISPATCH_INSTRUCTIONS`. `solve_dispatch` runs dynamic programming, verifies it against exhaustive enumeration, writes the CSV and Markdown artifacts, and returns the answer and artifact paths. `_required_dispatch_paths` rejects the turn unless both validated artifacts are published.

## Integration points

- `store.acquire_root_run`, `store.create_child_run`, and `store.finish_run` in `backend/src/fleet_rlm/db/sessions.py` own admission and persistence; the runtime only calls them.
- The sandbox is acquired through `_chat_sandbox` and `make_interpreter_factory`; sandbox lifecycle lives in [Sandboxes](systems--sandboxes).
- Skill selection returns a `SkillSelection` from `backend/src/fleet_rlm/skills.py`; details are in [Skills](systems--skills).
- Memory retrieval and post-turn consolidation are wired in `backend/src/fleet_rlm/http/turn_context.py`; see [Memory](systems--memory).
- Optimized artifacts arrive through `opt_runner.resolve_active_artifacts` in `backend/src/fleet_rlm/opt_runner/artifacts.py`; see [Optimization](systems--optimization).
- The frame protocol and endpoint contract are documented in [SSE streaming](api--sse-streaming) and [Turns](features--turns).

## Key source files

| File | Content |
| --- | --- |
| `backend/src/fleet_rlm/http/chat.py` | Admission, permit, SSE loop, trace endpoints |
| `backend/src/fleet_rlm/http/turn.py` | `TurnExecution` pipeline |
| `backend/src/fleet_rlm/http/turn_context.py` | Skill routing, memory retrieval, dispatch selection |
| `backend/src/fleet_rlm/http/turn_workspace.py` | Sandbox, hydration, artifacts, project tools |
| `backend/src/fleet_rlm/agent.py` | `Workspace`, `_Run`, delegation, interpreters |
| `backend/src/fleet_rlm/rlm.py` | Signature, program build, adapter, history, budgets |
| `backend/src/fleet_rlm/tools.py` | Events, web progress, host tool binding |
| `backend/src/fleet_rlm/dispatch.py` | Dispatch detection, budgets, action validation |
| `backend/src/fleet_rlm/dispatch_solver.py` | Solver executed inside the worker |
| `backend/src/fleet_rlm/ui_stream.py` | AI SDK frame mapping and activity stream |
| `backend/src/fleet_rlm/activity.py` | Activity rows and model call capture |

## Entry points for modification

- Change turn order or commit behavior in `TurnExecution` in `backend/src/fleet_rlm/http/turn.py`.
- Change the task contract or program construction in `WorkspaceTask` and `build_program` in `backend/src/fleet_rlm/rlm.py`.
- Change recursion, child persistence, or tool interception in `_Run` and `observe_tool` in `backend/src/fleet_rlm/agent.py`.
- Add a domain event type in `backend/src/fleet_rlm/tools.py` and map it in `UiStream._frames` in `backend/src/fleet_rlm/ui_stream.py`.
- Change how frames become browser message parts in `UiPartAccumulator` in `backend/src/fleet_rlm/ui_stream.py`.
- Adjust dispatch recognition, budgets, or validation in `backend/src/fleet_rlm/dispatch.py`.
- Tests that exercise these paths live in `backend/tests/test_phase2_engine.py` and `backend/tests/test_phase3_api.py`.
