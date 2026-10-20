# GEPA runner

Active contributors: Zachary Bensalem

`fleet optimize` is the only supported path from reviewed Turns to a compiled program. It curates a
dataset for one Session, scores the incumbent, runs native `dspy.GEPA` over train and dev, validates
the selected candidate against the incumbent in three paired passes on dev and holdout, writes a
candidate plus manifest, and stops. Installation requires a second command with explicit approval.
The implementation is `src/fleet_rlm/optimize/gepa.py`.

## Purpose

The runner exists to keep search, evidence, and installation separate. Three properties follow from
that separation:

1. **Isolation.** Every rollout runs in a fresh disposable Daytona runtime restored from an immutable
   replay snapshot, so one example cannot contaminate the next and search cannot read the mutable
   current workspace.
2. **Comparability.** Baseline and candidate are re-scored on the same examples, in the same
   configuration, with serving response caches disabled, three times each with alternating order.
3. **No implicit promotion.** A passing gate produces a saved candidate and a printed approval
   command. Nothing is installed until that command runs.

## Command surface

| Flag | Default | Meaning |
| --- | --- | --- |
| `--session` | required | Session whose compiled program is the incumbent and whose dataset is used |
| `--gepa-budget` | `light` | Named GEPA budget: `light`, `medium`, or `heavy` |
| `--max-metric-calls` | unset | Explicit search metric-call budget; mutually exclusive with `--gepa-budget` |
| `--threads` | `4` | Rollout concurrency, validated to 1 through 32 |
| `--validation-ratio` | `0.35` | Dev fraction, validated to 0.1 through 0.5 |
| `--approve VERSION` | unset | Install a previously evaluated candidate for this Session |

`--max-metric-calls` and `--gepa-budget` are a search budget, not a run budget. Reflection, judging,
retries, sandbox lifecycle, dataset loading, and final validation all cost additional work. Final
validation alone runs `2 × 3 × (dev examples + holdout examples)` Turn replays, which the runner logs
as `validation_rollouts`.

The same entry point is reachable from the terminal client as `/optimize`; that command shells out to
the CLI with the Session identifier and passes extra arguments through.

## How it works

```mermaid
sequenceDiagram
    participant CLI as fleet optimize
    participant S as Store
    participant D as curate_dataset
    participant G as dspy.GEPA
    participant V as paired validation
    participant A as artifacts

    CLI->>S: open, load runtime settings for Session
    CLI->>D: curate train, dev, holdout
    D-->>CLI: examples with replay identity and source group
    CLI->>CLI: load incumbent digest, build isolated factory
    CLI->>G: compile(baseline, trainset, valset=dev)
    G-->>CLI: selected candidate
    CLI->>V: 3 passes baseline and candidate on dev and holdout
    V-->>CLI: per-pass scores, errors, critical scores, objectives
    CLI->>A: promotion_gate, save program, write manifest
    A-->>CLI: gate verdict and report
    CLI-->>CLI: print report and approval command, install nothing
```

### 1. Settings and dataset

The runner rebinds settings with `settings_for_session`, so persisted Session overrides apply. It
builds the judge LM and calls `curate_dataset` with the Session, the optimization experiment name, the
validation ratio, and the evaluation experiment name. Curation reads PostgreSQL first and then MLflow,
deduplicating by `(source_session, replay_turn_id, replay_snapshot_sha256)`. PostgreSQL wins a
conflict. Fewer than eight examples or fewer than three source groups is a hard error with a message
that names the labeling command.

`grouped_split` assigns whole source groups to train, dev, or holdout. Task text is not part of the
grouping key, because two tasks from one source are still correlated. Groups containing a `critical`
example are pinned to holdout. The split needs two noncritical groups plus a critical group, or three
distinct groups when no critical case exists; otherwise it raises. Holdout is never passed to GEPA.

### 2. Incumbent and isolated factory

A `DaytonaSandboxManager` named `opt-template` is constructed only as a serialization template; no
sandbox is provisioned for it. The template `AdaptiveFleetEngine` loads the active file at
`.fleet/compiled/<session>.json` if it exists, and `template.compiled.digest` becomes
`incumbent_digest` in the dependency evidence.

`build_isolated_engine_factory` returns a callable that, per example, does the following:

1. Loads the immutable snapshot through `selected_snapshot`.
2. Compares `task`, `workspace_manifest`, `context_files`, `skills_catalog`, `memory_summary`, and
   `session_history` with the reviewed example, raising on any mismatch.
3. Rejects a snapshot captured under a different `SANDBOX_TRANSPORT`.
4. Builds a new namespace `opt-<uuid>` and a `DaytonaSandboxManager` with `disposable=True`.
5. Saves the current program to a temporary JSON file and restores the snapshot's replay files into
   the workspace.
6. Constructs a new `AdaptiveFleetEngine` pointed at that temporary file, attaches any Python
   artifact verification entries, and attaches a `WorkspaceDataset` when the snapshot has one.
7. Shuts the manager down and deletes the temporary file if any step raises.

The serving LMs are built once per factory and shared across rollouts rather than rebuilt per
example. `IsolatedFleetProgram.forward` calls that factory for every example, passes only
`workspace_manifest`, `skills_catalog`, `memory_summary`, `task`, `session_history`, and the replay
context, then always shuts the sandbox down and deletes the temporary artifact.

Gold fields such as `answer`, `expected_values`, `route`, and `structured_expectations` are never
forwarded into the engine.

### 3. Search

`dspy.GEPA` receives the shared metric, the reflection LM, an `InstructionProposer` over a
`ChatAdapter(use_json_adapter_fallback=False)`, the thread count, `track_stats=True`, `seed=0`, a log
directory under the compiled-program directory, and `use_mlflow=True` with
`mlflow_attach_existing=True` so iteration scores stream into the run opened by the runner. Budgets
pass through as either `{"auto": budget_name}` or `{"max_metric_calls": n}`.

The tunable surface is every named predictor's instruction text plus each `dspy.Flex` submodule's
source. A candidate that changes neither is rejected later by the gate. If the reflection model equals
the serving root model the runner prints a warning, because GEPA proposes better revisions with a
stronger model. The current configuration uses Claude Haiku 5.5 for reflection.

### 4. Paired validation

Before validation the runner creates settings with `fleet_root_cache=False` and `fleet_sub_cache=False`
and a second isolated factory covering all three splits, so neither program benefits from a serving
response cache. The incumbent template and the selected candidate each get wrapped in
`IsolatedFleetProgram` over that factory.

Three passes run `score_stage` on the full dev and holdout sets. Pass order alternates
baseline-then-candidate and candidate-then-baseline to reduce warmup and ordering effects.
`score_split` uses `dspy.Evaluate` with `failure_score=0.0`; a rollout that raises yields an empty
prediction and counts as an error. Per-pass results keep mean score, error count, per-example scores,
critical-case quality, mean objectives, and elapsed seconds. `summarize_passes` keeps every pass and
also produces averages across them, including per-example means and flattened critical scores.

The stored evaluation also records `policy_version`, the changed component names, and the marker
`validation_cache: "serving_response_cache_disabled"`.

### 5. Gate and artifacts

`promotion_gate` recomputes the verdict from the stored passes. It requires the current policy
version, exactly three passes per stage, finite scores and quality in `[0, 1]`, `usage_available`
of `1.0` for every split, a candidate with zero holdout errors, a nonempty critical holdout list with
every value equal to `1.0`, a strictly better mean dev score, a non-worse holdout score, non-regressed
aggregate quality on both splits, and at least one changed instruction or Flex source. Every failed
condition becomes a reason string.

The candidate program is written to `.fleet/compiled/candidates/<session>-<uuid>.json`, and a manifest
with the same stem plus `.manifest.json` records:

- `version`, `digest`, and `created_at`
- `dataset_lineage`: digest over the exact examples per split, split policy `source_group`, seed `0`,
  and split counts
- `evaluation`: policy version, summarized baseline and candidate passes, changed components, cache
  marker
- `gate`: `passed` and `reasons`
- `dependencies`: DSPy, GEPA, MLflow, Fleet, and Python versions, scorer version, configuration digest,
  code digest, and incumbent digest

The MLflow run logs per-split metrics, `gate_passed`, the candidate file, the manifest, the GEPA search
results, parameter counts, and a Markdown comparison report. The report shows a split table, a
per-holdout-example table, critical-case pass counts, objective movement, changed components, and the
verdict.

### 6. Approval

`--approve` is handled before any compilation. It validates that the version is a bare name starting
with `<session>-`, loads the manifest, reopens the Store, rebinds Session overrides, reads the active
incumbent digest, and calls `approve_candidate`. That function recomputes the gate, compares the
recorded dependencies with freshly computed ones, compares the incumbent digest with the current file,
compares the candidate bytes with the manifest digest, rejects a symlinked destination, and writes
atomically. Any mismatch raises `candidate evidence is stale; reevaluate against the current incumbent
and configuration` or a more specific error.

Approval is not a rollback path. An older manifest fails the dependency comparison because the code,
configuration, or incumbent digest has moved on. See
[Artifacts and approval](systems--optimization--artifacts-and-approval).

### 7. Load at the next Turn

The Session engine owns a `CompiledProgramFile` over `.fleet/compiled/<session>.json`.
`load_initial` applies the file at construction when it exists. `reload_if_changed` re-checks mtime
and size at the start of every Turn and reapplies only when they differ. Loading rejects a symlink or
non-regular file, caps the file at 10 MB, accepts a JSON object, strips a `program.` prefix used by
`IsolatedFleetProgram` saves, merges missing predictor state from `program.dump_state()`, and calls
`program.load_state`, which trial-loads a copy first so a bad artifact leaves the live program
unchanged.

The effective result: an approved candidate starts serving at the next Turn, without restarting the
server. A Session with no active file keeps its unmodified program.

## Integration points

- Dataset and replay rules: [Optimization](systems--optimization) and
  [Session and workspace](systems--session-and-workspace).
- Metric contract: [Evaluation and metrics](systems--optimization--evaluation-and-metrics).
- Loader and gate internals: [Artifacts and approval](systems--optimization--artifacts-and-approval).
- Program components under search: [Routing and programs](systems--engine--routing-and-programs).
- Live validation script: `scripts/verify_gepa_live.py --live` described in
  `docs/reference/evaluation.md`.

## Entry points for modification

- Budget names and defaults in `add_arguments`.
- Validation pass count in `VALIDATION_PASSES` in `src/fleet_rlm/optimize/artifacts.py`, not in the
  runner. Changing it requires the gate to stay consistent.
- Isolated rollout behavior in `build_isolated_engine_factory`. Preserve snapshot field comparison,
  transport check, fresh runtime, and unconditional cleanup.
- Paired pass ordering and cache disabling in `_compile`. Both are evidence properties.
- Report layout in `format_report`.
- Do not add an installation path that bypasses `approve_candidate`.

## Key source files

| File | Lines | Contents |
| --- | --- | --- |
| `src/fleet_rlm/optimize/gepa.py` | 511 | Command flow, isolated factory, search, validation, manifest, report |
| `src/fleet_rlm/optimize/artifacts.py` | 232 | `IsolatedFleetProgram`, `promotion_gate`, `approve_candidate`, `CompiledProgramFile` |
| `src/fleet_rlm/optimize/dataset.py` | 233 | `curate_dataset`, `grouped_split` |
| `src/fleet_rlm/optimize/scorers.py` | 749 | `fleet_metric` used as the GEPA metric |
| `src/fleet_rlm/sandbox/manager.py` | - | `DaytonaSandboxManager` with `disposable` and workspace helpers |
| `src/fleet_rlm/replay.py` | - | `selected_snapshot` and snapshot validation |
| `src/fleet_rlm/engine/programs.py` | - | `AdaptiveFleetEngine` and its `compiled` loader |
| `src/fleet_rlm/cli.py` | - | `fleet optimize` parser and dispatch |

## Related

- [Optimization](systems--optimization)
- [Evaluation and metrics](systems--optimization--evaluation-and-metrics)
- [Artifacts and approval](systems--optimization--artifacts-and-approval)
- [GEPA self-improvement](features--gepa-self-improvement)
- [Routing and programs](systems--engine--routing-and-programs)
- [Session and workspace](systems--session-and-workspace)
- [Design decisions](background--design-decisions)
