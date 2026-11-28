# Patterns

A pattern describes roles, state, and handoffs that solve a recurring problem.

| Pattern | Use it when |
| --- | --- |
| [The uncapped session](uncapped-session.md) | One tool-using conversation must remain useful after its history no longer fits in a model call. |
| [Agent identity and bounded delegation](agent-identity-and-delegation.md) | Actions must remain attributable to the agent, including when it acts for a user. |
| [Supervisor agent](supervisor-agent.md) | Agents need to act unattended, with review of risky actions and a way to stop drift. |
| [The shared session](shared-session.md) | People and agents need a durable room to coordinate work toward one goal. |
| [Interaction Agent](interaction-agent.md) | People need a responsive front door while work continues in the background. |
| [Outbox](outbox.md) | Multiple agents need to share a person’s attention without flooding them. |
| [Feed](feed.md) | Time-sensitive events need a fast response without a full agent turn on every event. |
| [Commitments](commitments.md) | Humans and agents need to carry accepted promises through to a verified resolution. |
| [Facts and Assumptions](facts-and-assumptions.md) | People and agents need to distinguish supported claims from provisional premises when deciding or acting. |

**Highest bar for long-term relevance.** A pattern should describe an enduring problem and a reusable arrangement that outlasts a particular model, provider, or prototype. Explain when to use it, where it breaks, and which claims are proposed, observed, or replicated. Link each evidence claim to its [study](../studies/README.md); don't promote a result beyond the conditions it tested.

Link to specs and prototypes for implementation details.

## Test index

| Pattern | First proposed check |
| --- | --- |
| Uncapped Session | [Compaction](../studies/01a-effective-context/README.md) and [archive recall](../studies/01b-archive-recall/README.md), tested separately. |
| Shared Session | [Scripted delivery, visibility, freshness, and correction faults](../studies/04a-shared-session/README.md). |
| Bounded Delegation | [Attribution, revocation, and the standing mask](agent-identity-and-delegation.md#first-study). |
| Supervisor Agent | [Approval friction, drift, and outbound disclosure](supervisor-agent.md#first-study). |
| Interaction Agent | [Latency under load without losing work](interaction-agent.md#first-study). |
| Outbox | [Timely decisions per human interruption](outbox.md#first-study). |
| Feed | [Timely outcomes versus activation cost](feed.md#first-study). |
| Commitments | [Follow-through across restarts, corrections, and missing receipts](commitments.md#first-study). |
| Facts and Assumptions | [Acting on current evidence under ambiguous checks](facts-and-assumptions.md#first-study). |

See the [evidence index](../studies/README.md#evidence-so-far) for checks that have actually run.
