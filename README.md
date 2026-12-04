# Systems of Agents

This is the research notebook for [Systems of Agents](https://systemsofagents.org/). I want to know which ways of building agent systems keep working when the context fills up, the user changes their mind, or the model gets replaced.

## What we have checked

- **Offline fixture:** scripted agents exercise the benchmark runner and its graders. This checks the harness, not model quality.
- **Pi restart:** a pinned Pi setup reopened the same session in a new process and recovered an OpenAI-compacted window. This checks one restart path. Whether a model finds and applies an old correction is [a separate, proposed study](studies/01b-archive-recall/README.md).
- **Shared rooms:** Ambion gives us an implementation to inspect. It does not tell us whether teams coordinate better.

The [evidence index](studies/README.md#evidence-so-far) records what each check supports and where it stops.

## Run the offline fixture

From the repository root, with Python 3.11+ and no API key:

```sh
cd benchmarks
python3 runner.py session --cut-after 3 --cut-after 6 --cut-after 9
```

## How you work with the system

A representative handles communication on the system’s behalf. An orchestrator coordinates the work. One agent can fill both roles, or separate agents can work together. See [Representation and Orchestration](chapters/representation-and-orchestration.md).

We use long-running assistance and expert-steered projects as settings for testing the same design questions: what people can steer, what keeps going in the background, and how the system shows what actually happened.

## Where to go next

- [Chapters and reading paths](chapters/README.md): design ideas and what would test them.
- [Studies](studies/README.md) and [benchmarks](benchmarks/README.md): experiments, results, and tasks we can rerun when models change.
- [Research sources](resources/README.md), [concepts](CONCEPTS.md), [explainers](explainers/README.md), [specs](specs/), and [prototypes](prototypes/): references and working materials.
- [Research and writing plan](ROADMAP.md) · [Code license](LICENSE)
