# Routing, evaluation, and optimization
Active contributors: Zachary BENSALEM

Optimization is an operator-only tooling lane. It does not add Fleet HTTP
routes, does not run inside product Turns, and never auto-applies a candidate.
The product runtime supplies bounded public evidence; scripts consume receipts,
curated exports, or opt-in provider runs.

## Two operator loops

```mermaid
flowchart LR
    P["public SSE / Tool facts"] --> R["routing_eval"]
    R --> RR["routing receipt"]
    D["redacted export"] --> V["validate + 60/20/20 split"]
    V --> G["GEPA reflection"]
    G --> E["write-once evidence + candidate hash"]
    E --> H["human code review"]
    H --> S["manual signature edit"]
```

### Routing evaluation

`src/fleet_rlm/rlm/routing_eval.py` measures whether a Run selected the least
expensive suitable capability:

1. `python_native` for deterministic Python/REPL work;
2. `semantic_single` for one bounded `llm_query`;
3. `semantic_batched` for independent `llm_query_batched` judgments;
4. `recursive_child` for a self-contained iterative subproblem; and
5. `recursive_depth_fallback` when a child attempts another delegation and the
   bounded Sub LM answers without a grandchild Sandbox.

The classifier consumes Tool counts, recursive summaries, child iteration
counts, prompt-size bounds, child Sandbox counts, latency, and final answer
text. It never needs private model prompts or chain-of-thought. Answer
correctness and routing efficiency are separate scores: a correct answer with
an unnecessary child remains a routing miss.

### GEPA signature optimization

`src/fleet_rlm/optimization/` validates expectation-bearing, redacted
optimization exports before any search. Exports require at least 25 records,
stable safe IDs, provenance redaction versions, and no attachment/database/path/
secret/token markers. A deterministic seed creates a 60/20/20 train,
selection, and sealed-test split. The public manifest exposes IDs for train and
selection and only a count/digest for the sealed test.

The development GEPA smoke uses a synthetic deterministic evaluator. Candidate
text is not executed, the FRONTIER LM is used only for reflection, the maximum
evaluation count and cost cap are explicit, and the receipt is marked
`promotion_eligible = false`. The production `run` command currently fails
closed: stable gateway policy, trusted judges, sealed evidence, and a strict
Daytona proof are prerequisites that are not yet authorized.

`EvidenceStore` is write-once, uses a per-run 0700 directory and 0600 files,
refuses overwrite, and validates paths below the run root. Strict Daytona proof
receipts contain only policy identity, Snapshot, normalized gateway domains,
controls, and pass/fail outcomes. A development canary is evidence only; it
cannot create `ValidatedStrictDaytonaProof`.

## Product versus tooling

| Path | Status | Persistence/effects |
| --- | --- | --- |
| Normal Turn execution | Product | Uses the composed runtime, SQL Run/Turn state, and Workspace Volume |
| `run_routing_scenario()` | Opt-in evaluator | Caller-owned runtimes; no Session or Turn persistence |
| `scripts/benchmarks/run_routing_eval.py --live` | Opt-in evaluator | Temporary SQLite and unique Volume; bounded answer hashes/facts |
| `scripts/optimize/optimize_signature_gepa.py preflight` | Opt-in planning | Validates export and writes non-spending receipt |
| `development-smoke` | Opt-in development tooling | Synthetic evaluator, reflection cost cap, non-promotable candidate |
| Production GEPA candidate execution | Blocked | `require_live_execution_capability()` fails closed |

Optimization outputs are evidence, not deployment artifacts. A human reviews
the candidate diff and manually edits
`src/fleet_rlm/rlm/signature.py`.

## Source map

| Concern | Full path |
| --- | --- |
| Routing classes, facts, scores | `src/fleet_rlm/rlm/routing_eval.py` |
| Dataset validation and splitting | `src/fleet_rlm/optimization/dataset.py` |
| Serializable records and public manifest | `src/fleet_rlm/optimization/types.py` |
| Write-once proof/evidence store | `src/fleet_rlm/optimization/evidence.py` |
| GEPA preflight and development smoke | `src/fleet_rlm/optimization/gepa_runner.py` |
| Aggregate GEPA MLflow trace | `src/fleet_rlm/optimization/mlflow_observability.py` |
| Routing CLI | `scripts/benchmarks/run_routing_eval.py` |
| GEPA CLI | `scripts/optimize/optimize_signature_gepa.py` |

See [routing evaluation](features--routing-evaluation),
[live verification](features--live-verification), and
[evaluation and optimization](how-to-contribute--tooling).
