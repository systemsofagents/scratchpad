# Systems of Agents

How do we assemble agents that do useful work reliably over weeks and months? A personal agent should honor last month's correction. A group should make progress without overwriting each other's work. A research swarm should turn many attempts into results someone else can verify.

This repository is a public research notebook and the foundation for a book-length synthesis. It separates reusable designs from proposed experiments and measured results. The current catalog is a set of hypotheses, not a claim that the systems work in production.

## Start with the system you want to build

| If you want to build… | Start here |
| --- | --- |
| **A personal agent** that stays responsive and follows through | [Interaction Agent](patterns/interaction-agent.md) → [Feed](patterns/feed.md) → [Uncapped Session](patterns/uncapped-session.md) → [Commitments](patterns/commitments.md) |
| **A room for people and agents** with shared work and bounded authority | [Shared Session](patterns/shared-session.md) → [Identity and Delegation](patterns/agent-identity-and-delegation.md) → [Supervisor Agent](patterns/supervisor-agent.md) |
| **A research swarm** that accumulates verified progress | [Facts and Assumptions](patterns/facts-and-assumptions.md) → [Shared Session](patterns/shared-session.md) → [Guided Search at Equal Spend](studies/03a-guided-search/README.md) |

New to the terminology? Start with [Concepts](CONCEPTS.md). To see the boundaries meet, read the [proposed booking correction fixture](studies/04a-shared-session/README.md#cross-pattern-regression-fixture).

## What we have checked

The no-key benchmark fixture demonstrates the runner, not model quality. A pinned Pi prototype recovered an OpenAI-compacted session across two separate processes; that checks one restart path, not how well repeated compaction preserves work. Ambion gives an implementation precedent for shared rooms, not an outcome study. The [evidence index](studies/README.md#evidence-so-far) records the checks and limits.

Try the offline fixture from the repository root with Python 3.11 or newer:

```sh
python3 --version
cd benchmarks
python3 runner.py session --cut-after 3 --cut-after 6 --cut-after 9
```

## How the work is organized

- [**Patterns**](patterns/README.md) describe stable responsibilities, handoffs, and boundaries. They have the highest bar for long-term relevance.
- [**Studies**](studies/README.md) test one claim against a baseline and preserve results, including failures and null results.
- [**Benchmarks**](benchmarks/README.md) give us repeatable tasks and graders to rerun as models change.
- [**Explainers**](explainers/README.md), [**specs**](specs/), and [**prototypes**](prototypes/) separate how something works today, what we want to design, and what we can run.

Start with a task whose outcome can be checked. Hold the workload, tools, and budget fixed while changing one part of the system. Measure verified outcomes, recovery, cost, and latency. Rerun the same fixtures as models change. The [research and writing plan](ROADMAP.md) shows how those results feed the book.

[Website](https://systemsofagents.org/) · [Code license](LICENSE)
