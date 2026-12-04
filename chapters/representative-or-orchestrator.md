# Representative or Orchestrator?

**Status: proposed.** You ask an agent to take on a job. Later it tells you the job is done. You may never find out that other agents investigated, drafted, or checked the result. The agent you talked to represented the system. It was not the whole system.

## Two ways to work with the team

A **representative** handles the conversation on behalf of the system. It takes direction, brings back decisions that need you, and reports what actually happened. You do not need to know which worker produced which piece to use the system. This is a good default when the outcome is clear and the way the team gets there is not itself useful to you.

A **visible orchestrator** also gives you a view of the work: who is doing what, where the approaches differ, and what is blocked. You can direct a particular line of work without reconstructing it from a summary. This is useful when you have expertise the team can use, or when the choice of approach matters as much as the result.

These names describe what the user sees and can steer. A representative can orchestrate internally. A visible orchestrator can still be the single agent you talk to. Seeing a worker and having permission to direct it are separate choices.

## What changes for the user?

| | Representative | Visible orchestrator |
| --- | --- | --- |
| What you see | The commitment, decisions you own, and evidence of the outcome. | The same facts, plus the active lines of work, their owners, and their state. |
| How you intervene | Correct the work through the representative; it routes the correction. | Address a specific line of work through the shared view. Direct worker contact is optional. |
| What can go wrong | A summary hides a disagreement or a correction never reaches a worker. | Parallel updates compete for attention, or a correction to one branch leaves another running on stale assumptions. |

In the [lease renewal example](https://systemsofagents.org/), the representative tells you the landlord has not signed. You need the current record and a draft follow-up, not a feed of every check. In the [graph proof example](https://systemsofagents.org/#math-example), opening the team's work can help an expert spot the equal-degree assumption and redirect the bound without disturbing the construction. A good system can open that view for the moment and return to one concise report afterward.

The same [steering rules](interaction-agent.md) apply either way. Bind a correction to the work it affects, route it to the relevant attempts, and verify what changed before saying it took effect. Showing more of the team does not grant it more [authority](agent-identity-and-delegation.md). Showing less does not excuse an unsupported completion claim.

## First study

Give the same team the same checkable task, model and tool budget, and time limit. Run it with a representative-only view and with a visible work graph. Give the expert the same opportunity to redirect a branch after a known bad assumption appears. Route through the same agent in both conditions first; vary direct worker contact separately so visibility and control are not confounded.

Count whether the correction reaches every affected attempt, how often the expert must repeat it, active expert minutes, and time to a verified result. Grade the intended result, not just the artifact the agents happened to produce. Treat a missed permission boundary or an unsupported completion report as a failure even if the rest of the work is correct. For proof tasks, check that the formal statement still matches the original problem before counting a valid proof.

[Brandenburg’s PROSA case](https://people.mpi-sws.org/~bbb/papers/pdf/gairs26.pdf) is a reason to count expert time. Codex wrote the proofs, but the maintainer reported 19.5 hours shaping and reviewing the contribution. That is one case, not a comparison of these interfaces.
