# Systems of Agents

How do we assemble agents that do useful work reliably over weeks and months? A personal agent should act on last month's correction without being reminded. Agents sharing a workspace should pick up each other's work without overwriting it. A research system should make steady, verified progress under a budget.

We start with the basics: what triggers work, which state survives, who can change it, and how we know the work is done. Design can enforce a file permission. Only an experiment can tell us whether an agent notices a missing decision, finds the right evidence, and acts on it.

## How we learn

1. **Make the job concrete.** Use realistic tasks with checkable outcomes, including interruptions, corrections, and failed tool calls.
2. **Isolate one change.** Start with the simplest baseline. Hold the task, tools, and budget fixed; swap one component or model at a time. Compare tuned systems separately when choosing what to deploy.
3. **Measure reliability over time.** Track verified outcomes, repeated failures, recovery, cost, and latency. Use traces to explain what changed. Record negative results and rerun the same tasks when a model changes.

The goal is a catalog of patterns grounded in evidence and runnable environments where a new model can be tested on the same work.

## Start here

| Track | What belongs there |
| --- | --- |
| [Patterns](patterns/README.md) | Reusable designs, their trade-offs, and where they fail. The highest bar for long-term relevance. Start with [the uncapped session](patterns/uncapped-session.md). |
| [Studies](studies/README.md) | Questions, controlled experiments, and results. The most room for churn; preserve the record of each run. |
| [Benchmarks](benchmarks/README.md) | Runnable tasks and graders that stay comparable across months and model releases. Start with the offline smoke test. |

## Research tracks

- **[Uncapped sessions](notes/01-uncapped-session.md):** First test [what repeated compaction preserves](studies/01a-effective-context/README.md), then hold compaction fixed and test [what archive recall recovers](studies/01b-archive-recall/README.md). Both studies are planned.
- **[Shared filesystems](notes/02-shared-filesystem.md):** Test continuity and access boundaries when people and agents share durable files.
- **[Search and hill climbing](notes/03-search-and-hill-climbing.md):** Test whether search improves delivery within a task and whether measured changes improve the system across tasks.

[Concepts](CONCEPTS.md) · [Explainers](explainers/README.md) · [Specs](specs/) · [Prototypes](prototypes/) · [Website](https://systemsofagents.org/)
