# Optimization
Active contributors: Zachary BENSALEM, Zochory


## Purpose

`src/fleet_rlm/optimization/` contains the offline signature-optimization
contracts and safe GEPA development lane. It is outside the live Turn path.
Production candidate execution is deliberately blocked until a future strict
Daytona evaluator, trusted judges, and sealed evidence contract are
authorized.

## Directory layout

```text
src/fleet_rlm/optimization/
├── types.py                 # public record and split contracts
├── dataset.py               # export validation and deterministic splitting
├── curated_input.py         # one-use host-owned input capability
├── evidence.py              # write-once run evidence and proof receipts
├── gepa_runner.py           # preflight, development smoke, production blocker
├── mlflow_observability.py  # aggregate-only development trace
├── routing.py               # public-fact routing evaluation
└── daytona.py               # strict evaluator policy/lifecycle types
```

The optional `optimize` extra pins `gepa==0.1.4`. The current lane is exposed
through module functions in `gepa_runner.py`, not a separate full-optimization
script or public API route.

## Key abstractions

| Type / function | File | Description |
| --- | --- | --- |
| `OptimizationRecord` / `DatasetSplit` | `types.py` | Validated redacted record and deterministic partitions. |
| `load_export()` / `split_records()` | `dataset.py` | Accept the export schema and split records by stable id. |
| `CuratedEvaluationStore` | `curated_input.py` | One-use capability for bounded detached reads. |
| `EvidenceStore` | `evidence.py` | Write-once evidence directory. |
| `preflight()` | `gepa_runner.py` | Non-spending input validation and production blocker receipt. |
| `run_development_smoke()` | `gepa_runner.py` | Explicit GEPA reflection against synthetic deterministic scoring. |
| `require_live_execution_capability()` | `gepa_runner.py` | Always blocks production candidate execution. |
| `OptimizationSandboxPolicy` | `daytona.py` | Future strict evaluator policy shape. |
| `RoutingScore` | `routing.py` | Answer and route efficiency results from public facts. |

## How it works

`preflight()` validates a `fleet.optimization-export/v1` document, computes a
bounded official GEPA metric-call budget, and writes a non-spending receipt.
The dataset rejects raw state and splits stable records deterministically.

`run_development_smoke()` requires explicit `FLEET_LIVE=1`, the
`fleet-rlm[optimize]` extra, `DATABRICKS_HOST`, and `DATABRICKS_TOKEN`. GEPA
reflects through the host-owned `FRONTIER` model tier, but evaluation is
synthetic and deterministic. Candidate instruction text is never executed.
Evidence is write-once, traces contain aggregate metadata, and every completed
receipt has `promotion_eligible = false`.

`require_live_execution_capability()` remains an unconditional production
blocker. The `daytona.py` evaluator types describe a future strict lifecycle;
they are not a shipped live optimization path.

```mermaid
graph TD
    Export["fleet.optimization-export/v1"] --> Dataset["load_export + split_records"]
    Dataset --> Preflight["preflight"]
    Preflight --> Evidence["write-once EvidenceStore"]
    Dataset --> Smoke["run_development_smoke"]
    Smoke --> GEPA["official GEPA reflection"]
    GEPA --> Receipt["non-promotable candidate receipt"]
    Block["require_live_execution_capability"] --> Stop["production execution blocked"]
```

## Integration points

- Candidate instructions originate from `FleetRLMSignature` in
  `src/fleet_rlm/rlm/program.py`.
- Routing evidence is defined in [Routing evaluation](features--routing-evaluation).
- Aggregate development traces use
  `src/fleet_rlm/optimization/mlflow_observability.py`.
- Policy and credentials still resolve through
  [Configuration](systems--configuration), but optimization's explicit live gate
  is separate.

## Entry points for modification

- Export and split rules: `dataset.py`.
- Capability and evidence boundaries: `curated_input.py` and `evidence.py`.
- GEPA safety gates: `gepa_runner.py`.
- Future strict evaluator: `daytona.py`.
- Keep promotion manual; candidate text must not be auto-applied.

## Key source files

| File | Role |
| --- | --- |
| `src/fleet_rlm/optimization/gepa_runner.py` | Safe preflight, development smoke, and blocker |
| `src/fleet_rlm/optimization/dataset.py` | Dataset validation and partitioning |
| `src/fleet_rlm/optimization/evidence.py` | Immutable evidence and proof contracts |
| `src/fleet_rlm/optimization/curated_input.py` | Bounded input capability |
| `src/fleet_rlm/optimization/daytona.py` | Future strict evaluator shape |
| `pyproject.toml` | `optimize` extra and GEPA pin |
