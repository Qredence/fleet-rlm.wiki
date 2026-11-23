# Glossary

Use these terms when navigating the code and discussing changes. `GLOSSARY.md` is the canonical source.

| Term | Meaning |
| --- | --- |
| Session | Durable conversation that owns its Episode History, Runs, Files, and optional model override. |
| Workspace | Persistent per-Session file environment, divided into Input Files and Artifacts. |
| Input File / Artifact | An uploaded input for analysis / a generated file surfaced to the user. |
| File Manifest | Database inventory of the Workspace files, including sizes and digests. |
| Sandbox / Snapshot | An isolated compute environment / the prebuilt runtime image used to start it. |
| Turn / Run | A prompt and streamed response / one execution node within that Turn. |
| Root Run | The top-level Run that owns the Session's single-writer lock and commits history. |
| Subagent Run / Sub-LM Query | A delegated execution with fresh Python state / a direct or batched model request. |
| Execution Context | Ephemeral Python interpreter state for a single Run; separate from persistent Workspace files. |
| Episode History | Bounded replay of past Turns supplied to the model. |
| Call Budget / Recursion Depth | The tree-wide allocation for delegation and model queries / the nesting level, starting at zero. |
| Skill / Pinned Skill | Read-only instructions and resources / a Skill explicitly requested for a Turn. |
| Memory | Distilled knowledge available for later retrieval after approval, scoped to a Session or globally. |
| Deployment Settings | Effective defaults for this deployment; some can be overridden from the workspace UI. |
| Compiled Program / Calibrated Gate | Offline artifacts for optimized RLM state / tuned decisions linked to a pinned model snapshot. |
| Holdout Split | Evaluation examples withheld from training and validation. |

See [Data models](reference--data-models) for the persistence model and [Architecture](overview--architecture) for execution boundaries.
