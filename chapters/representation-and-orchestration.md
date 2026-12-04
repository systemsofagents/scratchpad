# Representation and Orchestration

**Status: proposed.** You may talk to one agent while several others do the work. The agent you talk to is not necessarily the whole system, or even the agent coordinating the work.

A **representative** handles communication on the system’s behalf. It takes direction, asks for decisions that need you, and reports what actually happened. An **orchestrator** coordinates the work. It assigns tasks, tracks dependencies, routes corrections to the affected workers, and checks that their results fit together.

These are distinct roles, not alternatives. One agent can do both, or a representative can work with a separate orchestrator. Neither role dictates what the user sees: a representative can show the work in detail, and an orchestrator can operate entirely in the background. Seeing a worker is also different from having permission to direct it.

## How the roles work together

In the [lease renewal example](https://systemsofagents.org/), the orchestrator makes sure a scheduled check uses the latest lease and that it doesn’t send a duplicate follow-up. The representative tells you the landlord hasn’t signed and brings you a draft. You don’t need to see every check.

In the [graph proof example](https://systemsofagents.org/#math-example), the representative shows an expert the stuck line of reasoning and takes their correction. The orchestrator routes it to the agents working on the upper bound without restarting the construction. The expert can steer a specific line without talking to every worker.

The handoff matters: a representative can acknowledge a correction that never reaches the work, and an orchestrator can apply it without giving the representative enough evidence to report what changed. Bind each correction to the affected work and verify that it took effect before reporting it. Neither role expands the system’s [authority](agent-identity-and-delegation.md) or changes the [steering rules](interaction-agent.md).

## First study

Hold the team, task, model and tool budget, time limit, and how representation and orchestration are assigned fixed. Compare a concise summary view with a visible work graph. Give the expert the same opportunity to redirect a branch after a known bad assumption appears. Route corrections through the same representative in both conditions. Vary direct worker contact or the assignment of the two roles separately.

Count whether the correction reaches every affected attempt, how often the expert must repeat it, active expert minutes, and time to a verified result. Grade the intended result, not just the artifact the agents happened to produce. Treat a missed permission boundary or an unsupported completion report as a failure even if the rest of the work is correct. For proof tasks, check that the formal statement still matches the original problem before counting a valid proof.

[Brandenburg’s PROSA case](https://people.mpi-sws.org/~bbb/papers/pdf/gairs26.pdf) is a reason to count expert time. Codex wrote the proofs, but the maintainer reported 19.5 hours shaping and reviewing the contribution. That is one case, not a comparison of these interfaces.
