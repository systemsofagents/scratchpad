# Archetypes

**Status: proposed.** Some agents are optimized to do a certain kind of work. Others exist to help agents do their work. Call the second group **meta-agents**. This distinction is about what an agent is responsible for, not which model it runs or how much autonomy it has.

## Three starting archetypes

| Archetype | What it is responsible for |
| --- | --- |
| **Task-oriented agent** | Produces or checks a result for a class of tasks. A proof agent might develop a bound or look for a counterexample. |
| **Representative** | A meta-agent that communicates on the system’s behalf. It takes direction, brings decisions back to the user, and reports what actually happened. |
| **Orchestrator** | A meta-agent that coordinates the work. It assigns tasks, tracks dependencies, routes corrections, and makes sure the results fit together. |

These are roles, not mutually exclusive agent types. One agent can represent the system and orchestrate its work, or different agents can take on those responsibilities. How much the user can see or steer is a separate choice. This is a starting set, not a complete taxonomy.

## How the roles work together

In the [lease renewal example](https://systemsofagents.org/), the orchestrator makes sure a scheduled check uses the latest lease and that it doesn’t send a duplicate follow-up. The representative tells you the landlord hasn’t signed and brings you a draft. You don’t need to see every check.

In the [graph proof example](https://systemsofagents.org/#math-example), the representative shows an expert the stuck line of reasoning and takes their correction. The orchestrator routes it to the agents working on the upper bound without restarting the construction. Those proof agents are task-oriented: they develop arguments and check whether they hold. The expert can steer one line without talking to every worker.

The handoff matters: a representative can acknowledge a correction that never reaches the work, and an orchestrator can apply it without giving the representative enough evidence to report what changed. Bind each correction to the affected work and verify that it took effect before reporting it. Neither role expands the system’s [authority](agent-identity-and-delegation.md) or changes the [steering rules](interaction-agent.md).

## First study

Hold the team, task, model and tool budget, time limit, and how representation and orchestration are assigned fixed. Compare a concise summary view with a visible work graph. Give the expert the same opportunity to redirect a branch after a known bad assumption appears. Route corrections through the same representative in both conditions. Vary direct worker contact or the assignment of the two roles separately.

Count whether the correction reaches every affected attempt, how often the expert must repeat it, active expert minutes, and time to a verified result. Grade the intended result, not just the artifact the agents happened to produce. Treat a missed permission boundary or an unsupported completion report as a failure even if the rest of the work is correct. For proof tasks, check that the formal statement still matches the original problem before counting a valid proof.

[Brandenburg’s PROSA case](https://people.mpi-sws.org/~bbb/papers/pdf/gairs26.pdf) is a reason to count expert time. Codex wrote the proofs, but the maintainer reported 19.5 hours shaping and reviewing the contribution. That is one case, not a comparison of these interfaces.
