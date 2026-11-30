# Systems of Agents

How do we assemble people and agents that do useful work reliably over weeks and months? This public research notebook separates reusable designs, proposed experiments, and measured results. The chapters describe designs we’re testing, not a claim that the systems work in production.

## Two research pillars

### Personal agent

Preserve commitments and the intent behind them. Let people steer work while it runs, keep background work moving when they are away, and show what was actually delivered.
### Research swarm

Give agents scoped mandates to explore different lines of a hard problem. Use independent checks to separate promising ideas from results the group can build on, then measure verified progress under a budget.

Shared rooms, scoped authority, and evidence link the two.

## Start with the system you want to build

| If you want to build… | Start here |
| --- | --- |
| **A personal agent** that responds, notices changes, and follows through | [Steering](chapters/interaction-agent.md) → [Feed](chapters/feed.md) and [Outbox](chapters/outbox.md) → [Uncapped Session](chapters/uncapped-session.md) and [Commitments](chapters/commitments.md) |
| **A room for people and agents** with shared work and bounded authority | [Shared Session](chapters/shared-session.md) → [Identity and Bounded Delegation](chapters/agent-identity-and-delegation.md) → [Oversight](chapters/supervisor-agent.md) |
| **A research swarm** that accumulates verified progress | [Facts and Assumptions](chapters/facts-and-assumptions.md) → [Shared Session](chapters/shared-session.md) and [Commitments](chapters/commitments.md) → [Oversight](chapters/supervisor-agent.md) |

The [chapter index](chapters/README.md) answers four questions: how work gets directed, how it continues across people and agents, who can act and how we check the result, and what warrants reaching a person.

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

- [**Chapters**](chapters/README.md) describe stable responsibilities, handoffs, and boundaries. They have the highest bar for long-term relevance.
- [**Studies**](studies/README.md) test one claim against a baseline and preserve results, including failures and null results.
- [**Research resources**](resources/README.md) collect external case studies, source artifacts, and what their verification supports.
- [**Benchmarks**](benchmarks/README.md) give us repeatable tasks and graders to rerun as models change.
- [**Explainers**](explainers/README.md), [**specs**](specs/), and [**prototypes**](prototypes/) separate how something works today, what we want to design, and what we can run.

Start with a task whose outcome can be checked. Hold the workload, tools, and budget fixed while changing one part of the system. Measure verified outcomes, recovery, cost, and latency. Rerun the same fixtures as models change. The [research and writing plan](ROADMAP.md) shows how those results feed the book.

[Website](https://systemsofagents.org/) · [Code license](LICENSE)
