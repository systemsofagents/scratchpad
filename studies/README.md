# Studies

Studies are the working record of a research question. Expect the most churn here: protocols can evolve while exploratory, and new models or negative outcomes produce new results. Preserve the exact protocol and inputs used for each reported result.

| Study | State |
| --- | --- |
| [01A: Effective context under repeated compaction](01a-effective-context/README.md) | Planned reference study |
| [01B: Recovering decisions from archived history](01b-archive-recall/README.md) | Planned follow-up |
| [02A: Continuity from a shared filesystem](02a-shared-filesystem/README.md) | Proposed |
| [03A: Guided search at equal spend](03a-guided-search/README.md) | Proposed |
| [03B: Hill climbing across tasks](03b-system-hill-climbing/README.md) | Proposed |

## Standard for a result

Keep the question, baseline, comparison, preregistered success criteria when applicable, and known confounds next to the study. Before calling a result reproducible, pin the model and provider, harness commit, benchmark version and split, configuration and seeds, execution command, and budgets. Keep dated result records with denominators and uncertainty where appropriate, cost, latency, failure examples, and the narrow claim the run supports. Preserve null and negative results. Add a dated record for a rerun rather than replacing old evidence. Keep large or private traces out of Git; link only authorized, reproducible artifacts or supply sanitized slices.

Link findings back to [Patterns](../patterns/README.md). A runnable smoke test is evidence about the runner, not about model quality. Use [Benchmarks](../benchmarks/README.md) for shared execution and scoring; keep study-specific code here until another study needs it.
