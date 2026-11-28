# Studies

Studies change fastest. Explore freely, but preserve the setup behind every reported result.

| Study | State |
| --- | --- |
| [01A: Effective context under repeated compaction](01a-effective-context/README.md) | Planned reference study |
| [01B: Recovering decisions from archived history](01b-archive-recall/README.md) | Planned follow-up |
| [02A: Continuity from a shared filesystem](02a-shared-filesystem/README.md) | Proposed |
| [03A: Guided search at equal spend](03a-guided-search/README.md) | Proposed |
| [03B: Hill climbing across tasks](03b-system-hill-climbing/README.md) | Proposed |
| [04A: Shared-session coordination](04a-shared-session/README.md) | Proposed |

## Standard for a result

Keep the question, baseline, comparison, preregistered success criteria when applicable, and known confounds next to the study. Before calling a result reproducible, pin the model and provider, harness commit, benchmark version and split, configuration and seeds, execution command, and budgets. Keep dated result records with denominators and uncertainty where appropriate, cost, latency, failure examples, and the narrow claim the run supports. Preserve null and negative results. Add a dated record for a rerun rather than replacing old evidence. Keep large or private traces out of Git; link only authorized, reproducible artifacts or supply sanitized slices.

Use [Benchmarks](../benchmarks/README.md) for shared execution and scoring. Keep study-specific code local. Link findings to the [pattern](../patterns/README.md) they support or qualify.
