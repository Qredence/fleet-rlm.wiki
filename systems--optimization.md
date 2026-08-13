# Optimization
Active contributors: Zachary BENSALEM


Optimization is an offline, trusted-host lane that uses GEPA to search for better `FleetRLMSignature` instruction text. It never touches the live Turn path, never invokes `dspy.GEPA` at runtime, and never auto-applies a candidate. Promotion is a human code review that edits `src/fleet_rlm/rlm/signature.py` by hand.

## Purpose

The lane improves the RLM signature's instruction quality against a curated, redacted dataset while staying fail-closed. Candidate evaluation runs only on a trusted host, spends money only through explicit `FLEET_LIVE=1` opt-in, and records sanitized evidence. There is no Fleet HTTP surface for optimization jobs, because wrapping the trusted-host evaluator in the BYOK API would relax the loopback trust model for no functional gain.

## Directory layout

```
src/fleet_rlm/optimization/
├── __init__.py
├── curated_input.py      # host-owned canonical candidate/record input, bounded reads
├── dataset.py            # export validation + deterministic 60/20/20 split
├── evidence.py           # write-once evidence store + strict Daytona proof receipts
├── gepa_runner.py        # safe GEPA preflight + development smoke orchestration
├── mlflow_observability.py # fail-soft aggregate-only GEPA trace
└── types.py              # OptimizationRecord, DatasetSplit
scripts/optimize/
├── optimize_signature_gepa.py  # preflight / run / development-smoke CLI
└── optimize_signature_omni.py  # omni composition optimizer (default lane)
scripts/benchmarks/
├── judges.py / scorers.py / annotate_traces.py / rlm_eval_dataset.py
├── run_routing_eval.py / run_rlm_latency.py / run_prime_oolong.py / run_native_long_context.py
docs/how-to-guides/evaluation-optimization.md
```

## Key abstractions

| Type | File | Description |
| --- | --- | --- |
| Record/split types | `src/fleet_rlm/optimization/types.py` | `OptimizationRecord` and `DatasetSplit` with a non-disclosing public manifest. |
| Dataset validation | `src/fleet_rlm/optimization/dataset.py` | `load_export`, `validate_records`, `split_records`, and unsafe-value rejection. |
| Curated input | `src/fleet_rlm/optimization/curated_input.py` | `CuratedEvaluationStore` keeps canonical input on the host and exposes bounded detached reads. |
| Evidence store | `src/fleet_rlm/optimization/evidence.py` | Write-once JSON evidence and `StrictDaytonaProofReceipt` validation. |
| GEPA runner | `src/fleet_rlm/optimization/gepa_runner.py` | `preflight`, `run_development_smoke`, and fail-closed production blocker. |
| Optimizer trace | `src/fleet_rlm/optimization/mlflow_observability.py` | Aggregate-only MLflow trace for the development smoke. |

## How it works

```mermaid
flowchart TD
    EXPORT[curated export JSON] --> DATASET[dataset.py validate + split]
    DATASET -->|train / selection / sealed-test| SPLIT[DatasetSplit]
    SPLIT --> CLI[scripts/optimize/optimize_signature_gepa.py]
    CLI -->|preflight| PRE[non-spending receipt, release_blocked=true]
    CLI -->|development-smoke| SMOKE[run_development_smoke]
    SMOKE -->|FLEET_LIVE=1 + cost cap| GEPA[gepa.optimize_anything]
    GEPA -->|deterministic synthetic evaluator| CANDIDATE[best_candidate, non-promotable]
    SMOKE --> EVIDENCE[EvidenceStore write-once receipt]
    CLI -->|run| BLOCK[require_live_execution_capability -> blocked]
```

The safe GEPA baseline is `src/fleet_rlm/optimization/gepa_runner.py`. `preflight` validates the export, computes the evaluator-call budget, and returns a receipt with `release_blocked: true` because production strict Daytona evaluator policy is not yet authorized. `run_development_smoke` requires `FLEET_LIVE=1` and an explicit positive cost cap, then runs real GEPA only against a deterministic synthetic evaluator that never executes candidates; the reflection LM is the host-owned FRONTIER tier. Production execution is blocked by `require_live_execution_capability`.

The default omni lane is `scripts/optimize/optimize_signature_omni.py`. It composes parallel explore variants (distinct seeds), best-of selection on a validation aggregate, then a fresh continue run. GEPA is pinned to git commit `0310bb7b4952d4695718f9f557e450fd6781301e` (omni API `optimize_best_of` / `gepa.oa` engines), a documented deviation from `dspy==3.3.0`'s declared `gepa[dspy]==0.1.1`. Candidate Turn execution runs in-process on the trusted host and requires `FLEET_LIVE=1`; the optimized candidate is written to disk for human review.

Evidence stays write-once and sanitized. `src/fleet_rlm/optimization/evidence.py` `EvidenceStore` refuses to overwrite artifacts, and `validate_strict_daytona_proof` admits strict evaluator execution only from a validated, sanitized receipt that matches the exact policy it live-tested.

## Integration points

- The optimizer is a scripts-only lane; the backend never imports `scripts/`. It consumes `src/fleet_rlm/optimization/*` from the installed `fleet_rlm` package.
- Databricks UC manages the evaluation dataset and MLflow traces; see `docs/how-to-guides/evaluation-optimization.md` for the full pipeline.
- The FRONTIER model tier in `src/fleet_rlm/rlm/lm_factory.py` is reserved for offline reflection and never appears in a live Turn path.
- Benchmarks in `scripts/benchmarks/` measure the routing ladder, RLM latency, Prime Oolong, and native long-context runs; shared judge definitions live only in `scripts/benchmarks/judges.py`.

## Entry points for modification

- Add or tune the safe GEPA orchestration in `src/fleet_rlm/optimization/gepa_runner.py`.
- Change dataset validation or the deterministic split in `src/fleet_rlm/optimization/dataset.py`.
- Change evidence storage or strict-proof validation in `src/fleet_rlm/optimization/evidence.py`.
- Change the omni composition or engine selection in `scripts/optimize/optimize_signature_omni.py`.

## Key source files

| File | Role |
| --- | --- |
| `src/fleet_rlm/optimization/gepa_runner.py` | Safe GEPA preflight and development smoke. |
| `src/fleet_rlm/optimization/dataset.py` | Export validation and split. |
| `src/fleet_rlm/optimization/evidence.py` | Write-once evidence and strict proof receipts. |
| `src/fleet_rlm/optimization/curated_input.py` | Host-owned canonical input with bounded reads. |
| `src/fleet_rlm/optimization/mlflow_observability.py` | Aggregate-only optimizer trace. |
| `scripts/optimize/optimize_signature_omni.py` | Default omni composition optimizer. |
| `scripts/optimize/optimize_signature_gepa.py` | Safe GEPA baseline CLI. |
| `docs/how-to-guides/evaluation-optimization.md` | End-to-end evaluation and optimization guide. |

See [Observability](systems--observability) for the MLflow tracing that underlies optimization evidence, and [Persistence](systems--persistence) for the durable record the lane scores against.
