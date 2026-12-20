# Optimization

Active contributors: Zachary Bensalem

Fleet-RLM tunes its own serving programs offline. The optimization subsystem admits durable jobs in Postgres, runs each job in an isolated subprocess, scores candidates against a held-out split, and promotes only artifacts that pass a quality gate. Three serving targets exist (the root RLM, the Skill Selector, and the MemoryGate), plus two report-only evaluations (skill revision and procedure memory). `backend/src/fleet_rlm/opt_runner/` owns the host-side control plane; `backend/src/fleet_rlm/optimize/` owns the offline CLI that the worker subprocess executes.

## Purpose

- **Measure before changing.** Every candidate is compared against an incumbent using the same holdout cases, repeats, splits, and settings. Failed gates produce no artifact unless `--force` is passed.
- **Keep the serving database clean.** File-backed jobs (RLM with a JSONL dataset, Skill Selector, MemoryGate) need no database. Historical RLM runs and procedure-memory evaluations read Postgres, so they require an isolated Neon branch.
- **Own durable state in Postgres.** Jobs, datasets, and promotions are rows, so crashes, restarts, and concurrent workers are reconciled against the database instead of process memory.
- **Keep credentials on the host.** The worker subprocess receives an explicit environment allowlist, private temp files, and a scrubbed log tail. Credentials never appear in job status.

The evaluation guide is the normative reference for scores and reproduction steps (`docs/evaluation.md`). The [Skills](systems--skills) page covers how calibrated thresholds load at serving time; the [Memory](systems--memory) page covers how procedure evaluations gate Global approval.

## Directory layout

```
backend/src/fleet_rlm/
  opt_spec.py                 JobOptions, WorkerSpec, RlmIncumbent, ProgramKind
  opt_datasets.py             JSONL validation, splits/lineages, fixture resolution
  eval_metrics.py             RLM, Skill, and Memory verifiers and composite score
  eval_qualification.py       holdout evidence, gate checks, case reports
  skill_revision_eval.py      report-only skill revision benchmark worker
  opt_runner/
    admission.py              dataset/branch/incumbent resolution, job admission
    supervisor.py             subprocess supervision, progress, publication, cleanup
    artifacts.py              active promotions, incumbent snapshot, overview query
    cache.py                  0700 host SHA-256 cache for artifacts and datasets
    neon.py                   ephemeral Neon branch create/delete via REST
    common.py                 JobRunSpec, runtime protocol, env path helpers
  optimize/
    cli.py                    argparse entry point; --job-file dispatch
    offline.py                offline RLM program, recorded web, Daytona sandbox pool
    datasets.py               JSONL and historical-run loaders
    rlm_search.py             GEPA search, baseline, and holdout comparison
    rlm_gepa.py               GEPA compile wiring and progress callbacks
    rlm_cases.py              RlmExperiment modes, provenance digests
    reanchor.py               ReAnchor calibration for skills and memory gates
    common.py                 progress emitter, DB guard, MLflow reporting
  http/optimizations.py       optimization routes, job lifecycle, SSE stream
  http/providers.py           /optimizations/providers CRUD, probe, model refresh
  db/optimization.py          dataset, job, promotion transactions
backend/eval_datasets/
  rlm.jsonl, skills.jsonl, memory.jsonl, challenge-v1/cases.jsonl
  fixtures.py, project-reuse-v1/, skill_candidates/, skill_routing_implicit.jsonl
backend/skills/workflows/evaluate-memory/evaluate.py
```

## Key abstractions

| Abstraction | Where | Role |
| --- | --- | --- |
| `JobOptions` | `backend/src/fleet_rlm/opt_spec.py` | Admission budget limits shared by API and CLI (`max_metric_calls` 1–2000, `holdout_repeats` 1–20, `num_threads` 1–32, ratios strictly inside (0, 1)). |
| `WorkerSpec` | `backend/src/fleet_rlm/opt_spec.py` | Frozen worker input validated from `--job-file`; rejects contradictory experiment/candidate combinations before any work starts. |
| `RlmIncumbent` | `backend/src/fleet_rlm/opt_spec.py` | Snapshot of the serving RLM state with its source and canonical SHA-256; binds a job to one serving program. |
| `RlmExperiment` | `backend/src/fleet_rlm/optimize/rlm_cases.py` | Mode (`qualify`, `baseline`, `search`, `compare`) plus objective, GEPA variant, frontier, selector, and candidate paths. |
| `JobRunSpec` | `backend/src/fleet_rlm/opt_runner/common.py` | Resolved job inputs including role credentials, decision provider, dataset, and evaluation payload. |
| `OptimizationRuntimeLike` | `backend/src/fleet_rlm/opt_runner/common.py` | Protocol the supervisor needs from the app runtime: settings, sessionmaker, storage, skills, task and cancel maps. |
| `JobAdmissionError` | `backend/src/fleet_rlm/opt_runner/common.py` | Admission failure with a `not_found` flag that the route maps to 404 or 422. |
| `ActiveArtifacts` | `backend/src/fleet_rlm/opt_runner/artifacts.py` | Per-turn overlay of promoted artifacts and pinned per-target ReAnchor decision LMs. |
| `HoldoutEvidence` | `backend/src/fleet_rlm/eval_qualification.py` | Projected holdout rows and issues; `complete` is true only when the score is valid and no issue was recorded. |
| `OptimizationJob` | `backend/src/fleet_rlm/db/models.py` | Durable job row: target, status, stage, progress JSON, scores, artifact digest, cancel flag, heartbeat. |
| `OptimizationPromotion` | `backend/src/fleet_rlm/db/models.py` | One active promotion per target, enforced by a partial unique index; retains rolled-back history. |

## How it works

### Admission

`POST /api/optimizations/jobs` validates the request, resolves role credentials from registered providers, builds a `JobRunSpec`, and calls `opt_runner.admit_optimization_job`. Admission resolves the dataset, the branch mode, the incumbent snapshot, and (for frozen comparisons) the search candidate before writing the row:

- Dataset: a builtin id (`builtin:rlm`, `builtin:skills`, `builtin:memory`, `builtin:rlm:challenge-v1`), `db` for historical root runs, or a custom dataset UUID. A dataset whose target differs from the job target is rejected.
- Branch mode: `custom_branch` when a URL is supplied, `auto_neon` when Neon API key and project id are configured, `configured_branch` for `FLEET_OPTIMIZATION_DATABASE_URL`, and `direct_readonly` only for read-only JSONL evaluation with explicit opt-in. Any URL that resolves to the primary serving endpoint is refused.
- Incumbent: for native RLM jobs, the active promotion's artifact, the configured `FLEET_OPTIMIZED_PROGRAM_PATH`, or the native default, canonicalized and digested.
- Candidate: for `comparison_job_id`, the prior job must be a completed search on the same dataset whose incumbent, candidate digest, and frozen settings still match.

A partial unique index (`uq_optimization_jobs_one_active_per_target`) allows one queued or running job per target. On conflict the API reaps stale jobs using `FLEET_OPTIMIZATION_HEARTBEAT_STALE_SECONDS` and retries once.

### Supervision

`opt_runner.supervise_optimization_job` runs one job. It provisions an ephemeral Neon branch when the mode is `auto_neon`, materializes the dataset bytes into a private working directory, snapshots installed skills for the worker, writes `database.url`, `credentials.json`, `incumbent.json`, and `job.json` with private permissions, and starts the worker with an allowlisted environment. The worker command is one of three:

- `python -m fleet_rlm.optimize --job-file job.json` for RLM, skills, and memory.
- `backend/skills/workflows/evaluate-memory/evaluate.py` for procedure memory, which also requires the branch URL.
- `python -m fleet_rlm.skill_revision_eval` for skill revision.

The monitor polls a 0.5 s loop. Each tick reads newline-terminated JSONL lines from `progress.jsonl`, calls `store.update_optimization_job_progress` to heartbeat and read the cancel flag in one update, and records whether ownership was lost. A lost row (reaped or cancelled by another worker) stops the job without publishing. Cancellation sets the local cancel event; the monitor sends one `SIGTERM`, then `SIGKILL` after a 60 s grace period. Procedure memory and skill revision jobs get a 30-minute deadline and a longer cleanup grace sized to delete their sandbox pool.

After exit, the supervisor scrubs and trims the log tail to 32 KiB, verifies the worker report, checks the artifact digest and complete holdout evidence against admission, and uploads the artifact to `optimizations/artifacts/<job_id>/<target>.json` while the job still owns its slot. If ownership was lost during upload, the object is deleted.

```mermaid
sequenceDiagram
    participant UI as OptimizationPage
    participant API as http/optimizations.py
    participant DB as Postgres
    participant Sup as opt_runner/supervisor.py
    participant W as Worker subprocess
    participant S3 as Object storage
    participant Neon as Neon API

    UI->>API: POST /api/optimizations/jobs
    API->>DB: admit_optimization_job (incumbent, dataset, branch)
    API->>Sup: create_task(supervise_optimization_job)
    API-->>UI: JobDetail (queued)
    UI->>API: GET /jobs/{id}/events
    API-->>UI: event: snapshot
    Sup->>DB: update progress (stage=provisioning_branch)
    Sup->>Neon: POST branches (expires_at 48h)
    Neon-->>Sup: branch_id + connection URI
    Sup->>W: spawn with allowlisted env + job.json
    loop every 0.5 s
        Sup->>DB: heartbeat + read cancel_requested
        W-->>Sup: progress.jsonl + stdout log
    end
    W-->>Sup: report.json + artifact file
    Sup->>S3: put_object (verify digest)
    Sup->>DB: finish_optimization_job (completed)
    API-->>UI: event: done
    Sup->>Neon: DELETE branch
    UI->>API: POST /jobs/{id}/promote
    API->>DB: promote_optimization_artifact (incumbent check)
```

The SSE route `GET /api/optimizations/jobs/{job_id}/events` emits a `snapshot` event, then `update` only when the signature `(status, stage, cancel_requested, progress_json, log_tail)` changes, a `done` event on terminal status, and a comment ping after 30 idle ticks. Sessions are opened per poll and closed before yielding so a slow client never holds a connection.

### Datasets, splits, and fixtures

`opt_datasets.validate_and_summarize_jsonl` is the shared validator for uploads and the CLI. It enforces a 10 MiB / 2000-row ceiling, UTF-8, secret scanning on upload, minimum row counts (3 for RLM, 2 for skills and memory), and split rules: either every row declares `split` or none does; explicit RLM splits need non-empty train, val, and holdout; a `lineage` may never appear in two splits. Skill and memory rows treat explicit `val` as holdout so the final gate keeps its cases sealed.

A named fixture resolves through `CaseSpec` in `backend/src/fleet_rlm/opt_datasets.py`: `_named_fixture` tries `fixtures_module_path` first, then each directory in `fixtures_fallback_dirs` (a directory fixture reads every file plus an optional `web.json`). `resolve_case_fixtures` then merges inline `input_files` and `web_fixtures`; a missing `fixture_id` raises `KeyError` if the module had one and `FileNotFoundError` otherwise. Recorded web cases use the bundled web-research host module, not the network.

### Targets and qualification

**RLM (`target=rlm`)**: `optimize_rlm` splits train/val/holdout, evaluates the incumbent and the candidate on the same holdout repeats, and computes gate checks in `eval_qualification.rlm_gate_checks`: instructions changed, holdout composite score improved, correctness non-regression, zero blocking failures, zero paired pass-rate regressions. Frozen qualification adds a reliability check requiring every repeat to pass by submission without added Python errors. `eligible` additionally requires verified ground truth and `qualify` mode; `saved` allows `--force` to export a non-qualifying candidate for analysis, except in `compare` mode. `--search-only` runs GEPA on the training split, compares on validation, and keeps the holdout sealed; `--baseline-only` reports development-set failures without compiling; `--gepa-objective graded` is accepted only in search.

**Skill Selector and MemoryGate (`target=skills|memory`)**: both gates are standalone `dspy.Predict` programs (`SkillRouter` batches per-skill predictions in `backend/src/fleet_rlm/skills.py`; `MemoryGate` is a signature in `backend/src/fleet_rlm/memory.py`). `optimize_reanchor` fits decision thresholds with DSPy `ReAnchor` on the same routing or gate program chat uses, scores the holdout before and after, and gates on fitted parameters changed plus holdout score improved. Skill Selector adds an extra-activation allowance (at most five points above the uncalibrated router) and no new explicit exclusion violations; MemoryGate adds a false-positive-rate non-regression check. Saved skill artifacts record the resolved decision model so promotion can pin it; a floating model (`typesafe:jev-latest`) is rejected when loading.

**Skill revision (`target=skill_revision`)**: report-only and never promotable. `skill_revision_eval.evaluate` checks automatic routing selects `skill-creator`, reads the generated `SKILL.md` from Daytona, and probes the revised skill against a matching chart, a swapped chart, and a label-only control, producing `Passed`, `Failed`, or `Inconclusive`.

**Procedure memory (`target=procedure_memory`)**: report-only, started from Memory review through `backend/src/fleet_rlm/http/memory_evaluations.py`. The bundled workflow compares replayed turns with and without the procedure on `web-truncation-v1.jsonl` (8 train, 6 validation, 10 holdout cases) and then tests Global recall against isolated Postgres fixtures. The report carries a fingerprint over the serving models, limits, skill bytes, RLM state, and source files; Global approval requires an unchanged fingerprint and a qualified arm for the exact procedure content.

### Metrics and holdout evidence

`eval_metrics.rlm_metric` returns a `ScoreWithFeedback` combining a verifier with execution discipline: correctness is multiplied by 0.75 on iteration-limit fallback, then 0.05 is subtracted per Python error (max 0.15), per repeated URL open (max 0.10), and for exceeding the action target, clamped to `[0, 1]`. Verifier types are `exact`, `json`, `fact_checklist`, `artifact`, `rubric`, and `label_count`, with `has_verified_ground_truth` deciding whether a case can support qualification. `skill_metric` is full-set F1 with explicit exclusions scoring zero; `memory_metric` scores the save decision, action, and scope. `eval_qualification.holdout_evidence` projects DSPy results onto expected case and repeat keys without re-running the metric, and `summarize_holdout` reports pass rate, correctness, submit rate, mean actions, and Python errors.

### Promotion and rollback

`POST /api/optimizations/jobs/{job_id}/promote` refuses report-only targets, incomplete jobs, jobs without a saved artifact, and RLM candidates whose evidence does not bind to the current incumbent, dataset, and qualification mode. It validates the artifact by loading it (RLM state read, skill calibration decision-model check, MemoryGate `dspy.Predict` load) before mutating promotion state.

`db.promote_optimization_artifact` takes the per-target promotion index conflict guard and row locks, verifies the RLM incumbent still matches the active promotion (or the configured fallback), marks the previous promotion inactive with `rolled_back_at`, and inserts the new active row. Skill and memory promotions may pin the evaluated `(decision_provider_id, resolved_decision_model)`. Rollback deactivates the current row and optionally re-activates the most recent previously-promoted row, or falls back to env/default when `mode=env`.

At serving time `resolve_active_artifacts` overlays promoted artifacts onto settings for each turn and returns a `skill_selector_path` or `memory_gate_path` plus the pinned decision LMs; a failure to load a promoted artifact logs and falls back to env/default instead of breaking the turn.

## Integration points

- **Turns and skills**: `backend/src/fleet_rlm/http/turn.py` and `backend/src/fleet_rlm/http/turn_context.py` call `resolve_active_artifacts`; promoted Skill Selector and MemoryGate artifacts load through `opt_runner` and `skills.read_skill_calibration`. See [Skills](systems--skills).
- **Memory**: `backend/src/fleet_rlm/http/memory_evaluations.py` and `backend/src/fleet_rlm/http/workspace.py` use the supervisor for procedure evaluations and require the fingerprint to match at Global approval. See [Memory](systems--memory).
- **Sandboxes**: `backend/src/fleet_rlm/optimize/offline.py` provisions an ephemeral Daytona pool (up to 4 slots) for RLM rollouts and the memory workflow's pool of 2. See [Sandboxes](systems--sandboxes).
- **Persistence**: optimization tables, the active-job index, and the promotion lock live in `backend/src/fleet_rlm/db/`; migrations `0008_optimization_jobs`, `0009_optimization_extensions`, `0013_memory_evaluation_jobs`, and `0014_skill_revision_evaluation` own the schema. See [Persistence](systems--persistence) and [Data models](reference--data-models).
- **Providers**: `/api/optimizations/providers` in `backend/src/fleet_rlm/http/providers.py` stores encrypted provider credentials and models that jobs resolve into role credentials. See [Providers and models](features--providers-and-models).
- **API surface**: `/api/optimizations/overview`, `/datasets`, `/datasets/{id}/preview`, `/jobs`, `/jobs/{id}`, `/jobs/{id}/events`, `/jobs/{id}/cancel`, `/jobs/{id}/promote`, and `/targets/{target}/rollback`. See [Endpoints](api--endpoints).
- **Configuration**: `FLEET_OPTIMIZATION_DATABASE_URL`, `FLEET_NEON_API_KEY`, `FLEET_NEON_PROJECT_ID`, `FLEET_NEON_PARENT_BRANCH_ID`, `FLEET_OPTIMIZATION_STALE_TIMEOUT_SECONDS`, `FLEET_OPTIMIZATION_HEARTBEAT_STALE_SECONDS`, `FLEET_EVAL_DATASETS_DIR`, `FLEET_ARTIFACT_CACHE_DIR`, `FLEET_OPTIMIZED_PROGRAM_PATH`, `FLEET_SKILL_SELECTOR_PATH`, `FLEET_MEMORY_GATE_PATH`, `FLEET_DECISION_MODEL`, `FLEET_MLFLOW_*`, `FLEET_ALLOW_LOCAL_INTERPRETER`. See [Configuration](reference--configuration).

## Frontend

`frontend/src/pages/OptimizationPage.tsx` renders the control plane at `/optimization`: a `TargetSummaryGrid` showing each target's source (`promoted`, `env`, or `default`) with rollback actions, an `ActiveRunBanner` for the running job and its stage timeline, and five tabs (Runs, Metrics, Datasets, Providers, CLI & Environment). `use-optimizations.ts` loads the overview and job list, subscribes to `optimizationJobEventsUrl(jobId)` via a fetch-backed SSE reader that retries on transient failures and stops on non-retryable HTTP statuses, and exposes cancel, promote, and rollback calls. `RunInspectorPanel` renders per-run evidence, gate checks, and promotion blockers including `promotion_blocked_reason`; `LaunchOptimizationDialog` builds the request payload with per-role provider/model selection; `DatasetsSection` uploads and previews JSONL files; `ProvidersSection` manages optimization providers; `CliReferenceSection` prints the equivalent offline commands and capability flags. See [Web client](systems--web-client) for the design system conventions.

## Key source files

| File | Purpose |
| --- | --- |
| `backend/src/fleet_rlm/opt_spec.py` | Job options, `WorkerSpec` validation, incumbent snapshot, canonical digests. |
| `backend/src/fleet_rlm/opt_datasets.py` | JSONL validation, split and lineage rules, fixture resolution, DB endpoint comparison. |
| `backend/src/fleet_rlm/opt_runner/admission.py` | Dataset, branch, incumbent, candidate resolution and job admission. |
| `backend/src/fleet_rlm/opt_runner/supervisor.py` | Environment allowlist, private files, progress and cancel, log scrubbing, artifact publication, shutdown. |
| `backend/src/fleet_rlm/opt_runner/artifacts.py` | Active promotions overlay, RLM incumbent resolution, overview query. |
| `backend/src/fleet_rlm/opt_runner/cache.py` | Private SHA-256 cache and dataset backend dispatch. |
| `backend/src/fleet_rlm/opt_runner/neon.py` | Ephemeral Neon branch create and delete. |
| `backend/src/fleet_rlm/optimize/cli.py` | `python -m fleet_rlm.optimize` argument parsing and dispatch. |
| `backend/src/fleet_rlm/optimize/offline.py` | Offline RLM program, recorded web research, Daytona sandbox pool. |
| `backend/src/fleet_rlm/optimize/rlm_search.py` | Baseline, GEPA search, holdout comparison, frozen qualification. |
| `backend/src/fleet_rlm/optimize/reanchor.py` | ReAnchor calibration, save gates, Jev metadata, decision-model reminder. |
| `backend/src/fleet_rlm/optimize/datasets.py` | Dataset loaders and replayable historical-run loader. |
| `backend/src/fleet_rlm/eval_metrics.py` | Verifiers, composite RLM score, skill F1, memory gate score. |
| `backend/src/fleet_rlm/eval_qualification.py` | Holdout evidence, gate checks, case reports, frozen-search verification. |
| `backend/src/fleet_rlm/skill_revision_eval.py` | Skill revision benchmark probes and report. |
| `backend/src/fleet_rlm/http/optimizations.py` | Optimization routes, SSE stream, promotion and rollback API. |
| `backend/src/fleet_rlm/db/optimization.py` | Job admission transactions, progress, finish, promote, rollback. |
| `backend/skills/workflows/evaluate-memory/evaluate.py` | Procedure-memory replay and Global recall evaluation. |
| `frontend/src/pages/OptimizationPage.tsx` | Browser control plane page. |

## Entry points for modification

- **Add or change a gate**: `backend/src/fleet_rlm/eval_qualification.py` (`rlm_gate_checks`, `verify_frozen_search`, `verify_independence`) and `backend/src/fleet_rlm/optimize/reanchor.py` (`_build_reanchor_gate_checks`, `_skill_calibration_gates`). Gate names are surfaced in `backend/src/fleet_rlm/http/optimizations.py` and the run inspector, so update `frontend/src/components/optimization/optimization-report.ts` alongside.
- **Add a target**: extend `OptimizationTarget` in `backend/src/fleet_rlm/opt_spec.py` and `opt_datasets.VALID_OPT_TARGETS`, the DB check constraints in `backend/src/fleet_rlm/db/models.py` with a migration, `backend/src/fleet_rlm/opt_runner/admission.py` dataset and branch rules, `backend/src/fleet_rlm/opt_runner/supervisor.py` `_worker_command`, and the target list in the overview route.
- **Change job limits**: `JobOptions` in `backend/src/fleet_rlm/opt_spec.py` (also referenced by `JobRunSpec`), with matching defaults in `backend/src/fleet_rlm/optimize/cli.py`.
- **Change dataset validation**: `opt_datasets.validate_and_summarize_jsonl` is shared by the upload route, the preview route, and the CLI, so one edit covers all three; tests assert both paths agree (`backend/tests/test_optimization_ui_api.py`).
- **Change process supervision or cancellation**: `backend/src/fleet_rlm/opt_runner/supervisor.py` (`_WorkerMonitor`, `build_subprocess_env`, `_terminate_and_reap_proc`) and the cancel route in `backend/src/fleet_rlm/http/optimizations.py`; keep `shutdown_optimization_runtime` wired to the app lifespan in `backend/src/fleet_rlm/api.py`.
- **Change metrics or scoring**: `backend/src/fleet_rlm/eval_metrics.py` constants and verifier functions; `backend/src/fleet_rlm/optimize/rlm_search.py` binds them into `rlm_metric` and the provenance digest, and changing the file invalidates frozen search evidence by design.
- **Change serving artifact loading**: `backend/src/fleet_rlm/opt_runner/artifacts.py` (`resolve_active_artifacts`, `validate_artifact_before_promote`) and the per-turn callers in `backend/src/fleet_rlm/http/turn.py` and `backend/src/fleet_rlm/http/turn_context.py`.
- **Change the browser flow**: `frontend/src/pages/OptimizationPage.tsx`, `frontend/src/hooks/use-optimizations.ts`, and the components under `frontend/src/components/optimization/`.

## Related pages

- [Architecture](overview--architecture) for the component map and module boundaries.
- [Sandboxes](systems--sandboxes) for Daytona lifecycle and the sandbox pool.
- [Skills](systems--skills) for calibrated thresholds and decision models.
- [Memory](systems--memory) for procedure evaluation and Global approval.
- [Persistence](systems--persistence) for the optimization tables and locks.
- [Providers and models](features--providers-and-models) for role credential resolution.
- [Endpoints](api--endpoints) for the route reference.
- [Configuration](reference--configuration) for optimizer environment variables.
