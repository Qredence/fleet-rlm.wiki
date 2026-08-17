# Optimization

Active contributors: Zachary BENSALEM

## Purpose

`src/fleet_rlm/optimization/` plus the `scripts/optimize/` lane implement offline signature optimization for the Fleet RLM DSPy signature, on the trusted host and outside the Turn path. The goal is to improve `FleetRLMSignature` instruction text with GEPA (`optimize_anything`) against curated, redacted evaluation records, emitting receipts and candidate files as evidence for a human code review. Nothing is auto-applied to the runtime: promotion means a manual edit of `src/fleet_rlm/rlm/signature.py`, and production candidate execution remains intentionally fail-closed until strict Daytona evaluator proofs authorize it.

## Directory layout

```text
src/fleet_rlm/optimization/
├── __init__.py
├── types.py               # OptimizationRecord, DatasetSplit, public manifests
├── dataset.py             # curated export validation + deterministic 60/20/20 split
├── curated_input.py       # host-owned canonical candidate/record capability store
├── evidence.py            # write-once EvidenceStore + strict Daytona proof receipts
├── gepa_runner.py         # preflight + opt-in development GEPA smoke
└── mlflow_observability.py  # aggregate-only MLflow trace for the smoke run

src/fleet_rlm/daytona/optimization_evaluator.py  # disposable strict evaluator sandbox lifecycle
scripts/optimize/
├── AGENTS.md              # lane rules (FRONTIER tier, FLEET_LIVE=1, no HTTP surface)
├── optimize_signature_gepa.py    # preflight / run (fail-closed) / development-smoke CLI
└── optimize_signature_omni.py    # full omni composition optimizer (trusted host)
pyproject.toml             # optimize extra + gepa pinned-commit override
```

## Key abstractions

| Type / function | File | Description |
| --- | --- | --- |
| `OptimizationRecord` | `src/fleet_rlm/optimization/types.py` | One validated, redacted example (query, output contract, expectations, provenance, content sha256). |
| `DatasetSplit` | `src/fleet_rlm/optimization/types.py` | Deterministic train / selection / sealed-test partitions with a non-disclosing public manifest. |
| `load_export` / `split_records` | `src/fleet_rlm/optimization/dataset.py` | Validate a `fleet.optimization-export/v1` document (minimum 25 records, redaction markers enforced) and split it ID-stably. |
| `CuratedEvaluationStore` | `src/fleet_rlm/optimization/curated_input.py` | One-use host authority for canonical candidate + record input; untrusted code sees only a capability handle and bounded detached reads of at most 8 000 chars. |
| `EvidenceStore` | `src/fleet_rlm/optimization/evidence.py` | Write-once run evidence (`O_CREAT | O_EXCL`, mode 0700/0600) under `evidence_root / run_id`. |
| `StrictDaytonaProofReceipt` / `ValidatedStrictDaytonaProof` | `src/fleet_rlm/optimization/evidence.py` | Sanitized behavioral proof for one exact sandbox policy; validation returns execution authority only via a private issuer token. |
| `DevelopmentDaytonaCanaryReport` | `src/fleet_rlm/optimization/evidence.py` | Development-only egress-canary report; evidence for the smoke harness, never execution authority. |
| `preflight` / `run_development_smoke` / `require_live_execution_capability` | `src/fleet_rlm/optimization/gepa_runner.py` | Non-spending preflight, opt-in deterministic GEPA smoke, and the explicit production blocker. |
| `development_gepa_trace(metadata=...)` | `src/fleet_rlm/optimization/mlflow_observability.py` | Fail-soft MLflow root span accepting only a closed aggregate metadata vocabulary. |
| `OptimizationSandboxPolicy` | `src/fleet_rlm/daytona/optimization_evaluator.py` | Validated disposable-sandbox policy: trusted snapshot order, domain allow-list, no volume, ephemeral lifecycle. |
| `StrictDaytonaEvaluationLifecycle` | `src/fleet_rlm/daytona/optimization_evaluator.py` | Owns one fresh strict sandbox, RLM, prediction validation, and deletion attempt per evaluation. |

## How it works

### Curated input and evidence, host-side

Candidate instructions and curated records never enter an untrusted REPL as mutable state. `src/fleet_rlm/optimization/curated_input.py` canonicalizes the pair on the trusted host, digests it, and hands the sandbox only a `CuratedInputHandle` (transaction id, sha256, schema, byte size). The REPL can call a single broker tool, `read_curated_input`, which validates the capability with constant-time digests, restricts reads to a closed JSON-pointer allowlist, and returns bounded detached JSON chunks. The store is one-use: `consume()` seals the transaction.

`src/fleet_rlm/optimization/dataset.py` accepts only the `fleet.optimization-export/v1` schema, requires at least 25 records, rejects records whose fields or values reference raw state (paths, attachments, secrets, database URLs), and splits deterministically by record id into 60/20/20 train / selection / sealed-test partitions with at least five records each.

`src/fleet_rlm/optimization/evidence.py` persists every run under a run-id directory it refuses to overwrite, with an immutable manifest. A strict Daytona proof receipt records only policy identity and bounded outcomes; validation rejects any payload containing sandbox identity, candidate or record content, URLs, or provider details, and issuing authority is type-gated so callers cannot forge `ValidatedStrictDaytonaProof` without `validate_strict_daytona_proof`.

### The GEPA smoke and the fail-closed production path

`src/fleet_rlm/optimization/gepa_runner.py` exposes three tiers:

- `preflight(...)`: reads the export, enforces an explicit positive `--max-total-cost-usd` cap, computes the GEPA evaluator-call budget (8 exploration + 24 continuation rounds times selection size), and returns a `fleet.safe-gepa-preflight/v1` receipt with `release_blocked: true`.
- `run_development_smoke(...)`: real GEPA reflection over the host-owned FRONTIER LM, but scored only by a synthetic deterministic evaluator that checks retained instruction terms. It requires `FLEET_LIVE=1`, `DATABRICKS_HOST`/`DATABRICKS_TOKEN`, a development synthetic export (paths containing `.fleet_rlm` or `production` are rejected), `max_evals` between 1 and 8, and never executes candidate text. The receipt is `fleet.development-gepa-smoke/v1` with `promotion_eligible: false`.
- `require_live_execution_capability()`: raises `OptimizationPreflightError`; production GEPA execution is blocked until a stable production gateway, a production strict Daytona proof, trusted judges, and sealed evidence exist.

The full trusted-host lane is `scripts/optimize/optimize_signature_omni.py`. Because `dspy==3.3.0` pins `gepa[dspy]==0.1.1`, the native omni engine registry is unavailable from the packaged release, so the script composes `optimize_anything` runs itself: parallel explore variants with distinct seeds, best-of selection by validation aggregate, then a fresh continue run. It scores candidate Turns in-process against the UC-managed `fleet-rlm-quality-v2` dataset with shared Fleet judges from `scripts/benchmarks/judges.py`, writes a `fleet.signature-optimization/v1` receipt plus the candidate text, and requires `FLEET_LIVE=1`. `scripts/optimize/optimize_signature_gepa.py` is the narrower safe CLI (preflight / run / development-smoke) that reuses the `run_development_smoke` guard from `gepa_runner.py`, so direct callers cannot build the FRONTIER model or GEPA without the same live opt-in.

### Strict Daytona evaluator (future execution authority)

`src/fleet_rlm/daytona/optimization_evaluator.py` defines the sandboxed evaluator that will eventually execute untrusted candidates: `OptimizationSandboxPolicy` (trusted snapshot, domain allow-list only, no CIDRs, no volume, ephemeral, `auto_delete_interval` pinned to 0), `DisposableOptimizationSandboxFactory` (labels every sandbox with policy/run/candidate/record identifiers), and `StrictDaytonaEvaluationLifecycle`, which requires a `ValidatedStrictDaytonaProof` matching the exact policy, builds one fresh `dspy.RLM` with the fixed `StrictCuratedEvaluationSignature`, runs it under a timeout with host-selected LMs, validates typed output through `prediction_result`, and always attempts interpreter shutdown and sandbox deletion, surfacing cleanup failure as `StrictEvaluationCleanupError`.

### The gepa pinned-commit override and extras

`pyproject.toml` declares an `optimize` extra (`gepa>=0.1.1`), and `[tool.uv] override-dependencies` pins gepa to the git commit `0310bb7b4952d4695718f9f557e450fd6781301e`. This is a documented deviation from the `dspy==3.3.0` lock's declared `gepa[dspy]==0.1.1`: the optimizer lane needs the omni API (`optimize_best_of` / `gepa.oa` engines), which exists only on the gepa main branch as of 2026-08. The lane never invokes `dspy.GEPA`, so the two coexist; `make check` must stay green on every bump of that commit. The lane tests under `tests/unit/optimization` and `tests/unit/scripts/` run without live credentials; the `optimize` extra is required to import `gepa.optimize_anything`. Agentic engines (`autoresearch` / `meta_harness`) shell out to the local `claude` CLI, with an in-place JSON-envelope shim confined to `optimize_signature_omni.py` until upstream gepa fixes its claude-CLI parsing.

```mermaid
graph TD
    Export["fleet.optimization-export/v1 JSON"] --> DS["dataset.py: validate + 60/20/20 split"]
    DS --> Pref["gepa_runner.preflight()"]
    Pref --> EV["EvidenceStore preflight receipt"]
    DS --> Smoke["run_development_smoke (FLEET_LIVE=1, synthetic evaluator)"]
    Smoke --> GEPA["gepa.optimize_anything + FRONTIER reflection LM"]
    GEPA --> Trace["development_gepa_trace (aggregate-only MLflow)"]
    GEPA --> Receipt["fleet.development-gepa-smoke/v1 receipt, promotion_eligible=false"]
    Export2["UC fleet-rlm-quality-v2 dataset"] --> Omni["optimize_signature_omni.py (trusted host)"]
    Omni --> Cand["candidate text + signature-optimization receipt"]
    Cand --> Review["human review edits rlm/signature.py"]
    Proof["strict Daytona proof receipt"] -.->|future| Eval["StrictDaytonaEvaluationLifecycle"]
    Eval -.-> Cand
```

## Integration points

- `scripts/optimize/optimize_signature_gepa.py` imports only `fleet_rlm.optimization.*`; the dependency is one-way (backend never imports scripts). No `/api` routes expose optimization.
- `gepa_runner.py` uses the FRONTIER model tier from `src/fleet_rlm/rlm/lm_factory.py`, which is reserved for offline reflection and must never appear in a live Turn path.
- `src/fleet_rlm/daytona/optimization_evaluator.py` reuses `DaytonaCodeInterpreter`, `build_native_rlm`, `prediction_result`, and `observed_usage` from the Turn runtime (`src/fleet_rlm/rlm/dspy_contract.py`), validating outputs with the same typed contract the Turn path uses, but with its own fixed evaluator Signature.
- `development_gepa_trace` reuses `configure_tracing` from `src/fleet_rlm/observability/tracing.py` so the smoke run lands in the same MLflow deployment; see [Observability](systems--observability).
- Judges and datasets are shared with the benchmark lane; see [Routing evaluation](features--routing-evaluation) and the RLM runtime page at [RLM runtime](rlm-runtime/index.md).
- Process-level rules live in `scripts/optimize/AGENTS.md`; the Databricks quality loop around the lane is documented in `docs/how-to-guides/evaluation-optimization.md`.

## Entry points for modification

- Export contract or split ratios: `src/fleet_rlm/optimization/dataset.py` (`EXPORT_SCHEMA`, `MINIMUM_RECORDS`, `split_records`).
- Capability surface for untrusted reads: `src/fleet_rlm/optimization/curated_input.py` (`_ALLOWED_POINTERS`, `_MAX_READ_CHARS`).
- Evidence immutability or proof requirements: `src/fleet_rlm/optimization/evidence.py` (`_REQUIRED_CONTROLS`, `_REQUIRED_OUTCOMES`, `_FORBIDDEN_KEY_PARTS`).
- Smoke-run guard rails (evals cap, budget model, development-export rules): `src/fleet_rlm/optimization/gepa_runner.py`.
- Sandboxed evaluator policy and lifecycle: `src/fleet_rlm/daytona/optimization_evaluator.py`.
- Optimizer CLI behavior: `scripts/optimize/optimize_signature_gepa.py` and `scripts/optimize/optimize_signature_omni.py`.
- gepa pin / extras: `pyproject.toml` (`optimize` extra, `[tool.uv] override-dependencies`).

## Key source files

| File | Role |
| --- | --- |
| `src/fleet_rlm/optimization/types.py` | Serializable record and split contracts. |
| `src/fleet_rlm/optimization/dataset.py` | Export validation and deterministic partitioning. |
| `src/fleet_rlm/optimization/curated_input.py` | Host-owned canonical input capability. |
| `src/fleet_rlm/optimization/evidence.py` | Write-once evidence store and strict proof authority. |
| `src/fleet_rlm/optimization/gepa_runner.py` | Preflight, development smoke, production blocker. |
| `src/fleet_rlm/optimization/mlflow_observability.py` | Aggregate-only MLflow trace for the smoke run. |
| `src/fleet_rlm/daytona/optimization_evaluator.py` | Disposable strict evaluator sandbox lifecycle. |
| `scripts/optimize/optimize_signature_gepa.py` | Safe CLI (preflight / run / development-smoke). |
| `scripts/optimize/optimize_signature_omni.py` | Full omni composition optimizer on the trusted host. |
| `pyproject.toml` | `optimize` extra and gepa pinned-commit override. |
