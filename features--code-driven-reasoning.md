# Code-driven reasoning

Active contributors: Zachary Bensalem

Code-driven reasoning is the part of a Turn that writes Python, runs it in Daytona, reads the
result, and decides what to do next. Both execution routes use it. The primary RLM is the explicit
loop. Flex is a DSPy module that initially wraps an RLM when tools are present and whose source
GEPA can later rewrite.

## Purpose

The model does not answer a computational task from memory. It emits code, the host executes that
code in an isolated sandbox, and the model sees bounded stdout, stderr, return values, and errors.
The loop continues until the model submits an answer or a limit stops it.

The contract is deliberately narrow:

- Generated Python runs in Daytona, never in the API process.
- One execution is one `run_code` call with one bounded result.
- An unknown transport outcome aborts the Turn; it is never guessed or replayed.
- The final answer is judged partly on whether it came from observed execution.

## The loop

```mermaid
sequenceDiagram
    participant M as Model
    participant H as Host interpreter
    participant D as Daytona context
    participant T as Turn
    M->>H: action with reasoning and Python
    H->>D: run_code one cell
    D-->>H: FLEET_RESULT marker with captured output
    H-->>M: bounded observation, errors, return values
    M->>H: next action or SUBMIT
    H->>T: receipts, usage, artifact evidence
    T-->>M: reject ungrounded SUBMIT or accept answer
```

In practice:

1. DSPy's RLM asks the model for the next action using `FleetTask` and the shared instructions.
2. `DaytonaInterpreter` sends the code to the Session's Daytona context through one `run_code`
   transport call.
3. The sandbox captures stdout and stderr per execution, bounds them, and returns one
   `FLEET_RESULT` line. Host tool calls travel as locked `FLEET_CALL` lines and are answered by
   uploading a reply file.
4. The interpreter records the observation, updates the figures this namespace has seen, and
   returns feedback to the model.
5. The model either continues or submits the signature's output fields.

The primary RLM is constructed with `max_iters=16` and `max_llm_calls` taken from the Session's
`max_llm_calls_per_turn` setting, 150 by default. Those are per-invocation DSPy limits; the Turn
budget, deadline, and child tree are enforced by the sandbox manager on top of them.

## Instructions and stopping rules

`FleetTask` carries the task contract: workspace manifest, Skills catalog, memory summary, Session
history, execution route, task, and context in; `answer` and optional `learned_skill_note` out.
Its docstring adds one shared `STOPPING_RULES` block, used by both the signature and the sandbox
execution instructions.

The rules ask for:

- One target computation and one supporting check per code block.
- Submission on the next action once the answer and one supporting check agree.
- A supporting check being a known reference value, a self-consistency test, or a second
  computation that was already run.
- Reuse of computed variables instead of recomputation.
- More methods only after a failed check, disagreement, or an explicit request to verify.
- Exact copying of figures and syntax from sandbox output.
- Explicit imports, including math helpers.
- No reliance on a learned note or memory as the known reference value.

These are model instructions, not host-enforced completion guarantees. Offline tests verify the
submission contract and the guard behavior; they do not demonstrate that a live model follows the
stopping rules or that latency improves.

## Grounding and the submit guard

The interpreter exposes `output_fields` so the sandbox `SUBMIT` accepts the signature's fields
positionally or by keyword. Before accepting a submission, the host compares figures typed as
literals in the submitting code with figures that this namespace's inputs and executions have
actually shown.

- A figure computed from variables passes.
- A figure typed into code but never observed is rejected as ungrounded, and the model receives
  the rejection as iteration feedback.
- After two rejections in one namespace the answer is accepted and flagged as
  `ungrounded_submit` on the `sandbox.exec` span and as a stream event.
- The optional `learned_skill_note` produces a nonblocking `learned_note_warning` instead of
  blocking the answer.

This is a numeric heuristic at the typed precision. It is not proof of provenance or formula
correctness. A legitimate answer that happens to be typed literally can be rejected twice before
acceptance, which is why the cap exists.

## Learned notes

A Turn may return a short reusable observation. The note is written to the shared notes mount as
unreviewed, redacted Markdown and later reaches other Sessions as hints, newest first, with
near-duplicate summaries dropped and at most eight kept. Notes are not Skills and are never
synced to `.fleet/skills/`.

An empty note is valid. Instructions tell the model not to delay submission to create one, and to
copy executed syntax exactly rather than rewriting operators or formulas from memory.

## Execution receipts

Each `sandbox.exec` span covers one `run_code` call through result interpretation. It records
bounded redacted code and output, namespace identity, host-call count, and outcome. Remote Python
errors mark that span failed even when the model corrects the error and the Turn succeeds.

Related evidence:

- `sandbox_errors` counts remote Python failures.
- `submit_rejections` counts blocking host rejections.
- `lm_calls` counts shared budget units for the whole child tree.
- `artifact_changes` compares pre-Turn digests with host-collected artifact bytes.
- Skill helper receipts record helper and Skill names and whether the helper returned.

Receipts prove that an execution or helper was invoked and returned. They do not prove that a
script succeeded, that its output was correct, or that instructions were followed.

## What is not private chain-of-thought

The model's `reasoning` and code are model outputs that the runtime handles as data. They are not
a hidden internal state:

- The terminal client shows factual activity summaries and executes no private reasoning display.
- Activity previews redact keys that look like reasoning, thought, or scratchpad material, along
  with credential-like keys.
- MLflow trace export applies a recursive sanitizer that drops `thought` and `scratchpad` keys and
  credential-like fields, but it retains `reasoning` text for debugging after redacting credentials
  and bounding size.
- The sandbox execution result contains code, stdout, stderr, and return values. Those may include
  whatever the model printed.

Treat traces and artifacts as potentially sensitive. Neither the activity stream nor the trace
sanitizer is a complete data-loss-prevention boundary.

## Limits and failure behavior

- One execution is bounded by the remaining Turn deadline; the Turn default is 900 seconds.
- Captured output is bounded per execution and returned in one marker line.
- A failed transport makes the outcome unknown: the Turn aborts, the root sandbox is stopped, and
  the code is not replayed.
- A deadline interrupts the running cell and leaves the context usable.
- The shared budget covers routing, Skill selection, generation, and child actions. Exhaustion
  aborts the Turn rather than silently truncating the answer.

## Key source files

| File | Contents |
| --- | --- |
| `src/fleet_rlm/engine/signatures.py` | `FleetTask`, `STOPPING_RULES` |
| `src/fleet_rlm/engine/programs.py` | Primary RLM and Flex construction, dispatch |
| `src/fleet_rlm/sandbox/interpreter.py` | `DaytonaInterpreter`, `SUBMIT` handling, grounding guard |
| `src/fleet_rlm/sandbox/repl.py` | Host `run_code` transport and unknown-outcome error |
| `src/fleet_rlm/sandbox/runtime/repl.py` | Sandbox-side execution, markers, Skill helpers, receipts |
| `src/fleet_rlm/sandbox/manager.py` | Budget, deadline, receipts, artifact evidence |
| `src/fleet_rlm/engine/turn.py` | Persists answer, usage counters, artifact changes |
| `tests/engine/test_programs.py` | Route and program behavior with scripted models |
| `tests/sandbox/test_interpreter.py` | Submit guard and execution contracts |

## Related

- [Routing and programs](systems--engine--routing-and-programs)
- [Interpreter and bridge](systems--sandbox--interpreter-and-bridge)
- [Hybrid routing](features--hybrid-routing)
- [Child delegation](features--child-delegation)
- [Workspace files](features--workspace-file-handling)
- [Observability and traces](features--observability-and-traces)
- [RLM and Flex routes](primitives--routes-and-signatures)
- [Turn pipeline](systems--engine--turn-pipeline)
