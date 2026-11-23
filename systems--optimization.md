# Optimization

**Active contributors:** Zachary BENSALEM

Fleet separates answer-program optimization from decision calibration. `backend/src/fleet_rlm/optimize.py` runs DSPy GEPA for the RLM program and ReAnchor for the standalone TypeSafe Jev Skill Selector and Memory Gate. None runs inside a live Turn.

## Offline CLI

From `backend/`, set `NEON_BRANCH_URL` to an isolated Neon branch and supply reviewed data:

```sh
uv run python -m fleet_rlm.optimize --target rlm --database-url "$NEON_BRANCH_URL" --dataset rlm.jsonl
uv run python -m fleet_rlm.optimize --target skills --database-url "$NEON_BRANCH_URL" --dataset skills.jsonl
uv run python -m fleet_rlm.optimize --target memory --database-url "$NEON_BRANCH_URL" --dataset memory.jsonl
```

All targets require the branch URL even when they do not query it. The guard rejects the serving database's configured pooled and direct endpoints, including matching host, port, and database under different credentials or query options. It is a comparison against configuration, not proof of branch isolation. Keep the guard enabled and verify the branch separately.

| Target | Inputs and evaluation | Default output and deployment variable |
| --- | --- | --- |
| `rlm` (GEPA) | JSONL with `task` and `answer`, plus optional context, or the latest completed Root Runs on the branch when `--dataset` is omitted. Seeded train/validation/holdout split (60/20/20 by default); GEPA sees train and validation, and both incumbent and candidate are evaluated on the separate holdout. The built-in answer metric uses normalized exact match and token F1 partial credit; it does not verify Artifacts. | `artifacts/rlm_program.json` → `FLEET_OPTIMIZED_PROGRAM_PATH` |
| `skills` (ReAnchor) | JSONL with `task`, a known `expected_skill` for positive examples, and optionally `needs_skill`. Calibration uses the bundled/configured registry, not the `.installed` overlay. | `artifacts/skill_selector.json` → `FLEET_SKILL_SELECTOR_PATH` |
| `memory` (ReAnchor) | JSONL with `task`/`answer` or `turn_exchange`, a `worth_saving` label, and `action` (`insert`, `update`, or `skip`) and `scope` (`session` or `global`) labels. Optional `existing_memories` supplies context. This tunes the gate, not the distiller or review UI. | `artifacts/memory_gate.json` → `FLEET_MEMORY_GATE_PATH` |

The GEPA CLI only writes a new result on a strict holdout gain unless `--force` is supplied. RLM evaluations use ephemeral Daytona execution by default. The optional `--program flex` is an offline alternative, not a serving mode or an interchangeable RLM artifact. ReAnchor passes its seeded validation split to calibration (no validation split with only one example), reports before/after scores, and writes its output without requiring a gain. Review it against independent data before deploying.

## Loading an artifact

Set the matching deployment environment variable to the reviewed JSON file. The API validates a configured Compiled Program at startup and applies its state to invocation-scoped RLMs without overriding the request's serving model. The selector and gate load their configured calibration when the decision runs and the file exists. For ReAnchor, pin the exact TypeSafe Jev snapshot in `FLEET_DECISION_MODEL` and ensure it remains the effective decision model; a floating alias can change the probabilities the calibration relies on.

The browser's **Optimization** page (`/optimization`) reads `GET /api/settings` and shows configured paths, the effective decision model, and the MLflow experiment when configured. Its commands are copyable examples. It does not check whether a file exists or calibration loaded, run training, show evaluation results, upload artifacts, or deploy a candidate. See [Deployment Settings](features--deployment-settings), [Deployment](deployment), and [Tracing](how-to-monitor--tracing).

## Checked-in baselines and pilot

| Source | What it measures |
| --- | --- |
| `scripts/dspy_baseline.py` | Uncached repeated RLM and tool-free Flex evaluation on seven reviewed, fixture-free cases |
| `scripts/fleet_workflow_baseline.py` | Live HTTP Sessions, chat, Memory approval and recall, Skill pinning, and files; optional large-workspace checks |
| `scripts/gepa_pilot.py` | RLM correctness pilot using `FLEET_EVAL_DATABASE_URL` for the branch guard; training examples come from reviewed MLflow traces, not Neon |
| `docs/evaluation-baseline.md` | Recorded methodology and aggregate results |
| `backend/src/fleet_rlm/optimize.py`, `backend/src/fleet_rlm/api.py`, `frontend/src/pages/OptimizationPage.tsx` | CLI and artifact handling, serving load, and read-only browser view |

The recorded baseline was **49/50** for live HTTP workflows, **34/35** for offline RLM, and **35/35** for offline Flex. Median model calls, tokens, and trace time were **2 / 4,744 / 6.354 s** for RLM and **1 / 873 / 2.476 s** for Flex. The offline comparison excluded Workspace-dependent cases and does not measure Flex serving, delegation, or Workspace execution.

The GEPA pilot used seven training cases, six separately authored validation cases, and six frozen holdout cases from disjoint fixture lineages. It ran five comparisons per holdout case for each program. A separate live canary required higher exact correctness, all blocking cases passing, and zero paired regressions. Validation tied at 6/6 and GEPA retained the incumbent. Both holdout passes scored 30/30; no candidate qualified. The baseline misses were in answer generation, not a measured gate failure, so they did not justify ReAnchor. Keep row-level results and trace payloads private.
