# Patterns

A pattern describes roles, state, and handoffs that solve a recurring problem.

| Pattern | Use it when |
| --- | --- |
| [The uncapped session](uncapped-session.md) | One tool-using conversation must remain useful after its history no longer fits in a model call. |
| [Agent identity and bounded delegation](agent-identity-and-delegation.md) | Actions must remain attributable to the agent, including when it acts for a user. |
| [Supervisor agent](supervisor-agent.md) | Agents need to act unattended, with review of risky actions and a way to stop drift. |
| [The shared session](shared-session.md) | People and agents need a durable room to coordinate work toward one goal. |
| [Attention feed](attention-feed.md) | Time-sensitive events need a fast response without a full agent turn on every event. |
| [Commitments](commitments.md) | Humans and agents need to carry accepted promises through to a verified resolution. |
| [Facts and Assumptions](facts-and-assumptions.md) | People and agents need to distinguish supported claims from provisional premises when deciding or acting. |

**Highest bar for long-term relevance.** A pattern should describe an enduring problem and a reusable arrangement that outlasts a particular model, provider, or prototype. Explain when to use it, where it breaks, and which claims are proposed, observed, or replicated. Link each evidence claim to its [study](../studies/README.md); don't promote a result beyond the conditions it tested.

Link to specs and prototypes for implementation details.
