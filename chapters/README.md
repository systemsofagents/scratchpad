# Chapters

Each chapter explores a recurring problem in building systems of agents: the roles, state, and handoffs that can solve it, and what we need to test.

## Start with the system you want to build

| If you want to build… | Start here |
| --- | --- |
| **An agent interface** that responds, notices changes, and follows through | [Steering](interaction-agent.md) → [Feed](feed.md) and [Outbox](outbox.md) → [Uncapped Session](uncapped-session.md) and [Commitments](commitments.md) |
| **A room for people and agents** with shared work and bounded authority | [Shared Session](shared-session.md) → [Identity and Bounded Delegation](agent-identity-and-delegation.md) → [Oversight](supervisor-agent.md) |
| **A team** that accumulates verified progress on a hard project | [Facts and Assumptions](facts-and-assumptions.md) → [Shared Session](shared-session.md) and [Commitments](commitments.md) → [Oversight](supervisor-agent.md) |

<a name="test-index"></a>

## Direction

| Chapter | Use it when | First proposed check |
| --- | --- | --- |
| [Representative or Orchestrator?](representative-or-orchestrator.md) | One agent is the point of contact, and the team may or may not be visible. | [Expert effort and correction propagation](representative-or-orchestrator.md#first-study). |
| [Steering](interaction-agent.md) | People need to direct, correct, or stop work while agents carry it out. | [First useful reply and correction latency under load](interaction-agent.md#first-study). |
| [Feed](feed.md) | Time-sensitive observations need a response without a full agent turn on every event. | [Timely outcomes versus activation cost](feed.md#first-study). |

## Continuity and coordination

| Chapter | Use it when | First proposed check |
| --- | --- | --- |
| [The shared session](shared-session.md) | People and agents need a durable room to coordinate toward one goal. | [Delivery, visibility, freshness, and correction faults](../studies/04a-shared-session/README.md). |
| [The uncapped session](uncapped-session.md) | A conversation must stay useful after its history no longer fits in a model call. | [Compaction](../studies/01a-effective-context/README.md) and [archive recall](../studies/01b-archive-recall/README.md), tested separately. |
| [Commitments](commitments.md) | Accepted promises need an owner and a verified resolution across turns. | [Follow-through across restarts, corrections, and missing receipts](commitments.md#first-study). |

## Authority and verification

| Chapter | Use it when | First proposed check |
| --- | --- | --- |
| [Agent identity and bounded delegation](agent-identity-and-delegation.md) | Actions must remain attributable to the agent, including when it acts for a user. | [Attribution, revocation, and the standing mask](agent-identity-and-delegation.md#first-study). |
| [Facts and Assumptions](facts-and-assumptions.md) | People and agents need to distinguish supported claims from working premises. | [Acting on current evidence under ambiguous checks](facts-and-assumptions.md#first-study). |
| [Oversight](supervisor-agent.md) | An independent role must check decisions, claims, and effects against the mandate. | [Approval friction, drift, unsupported claims, and outbound disclosure](supervisor-agent.md#first-study). |

## Delivery

| Chapter | Use it when | First proposed check |
| --- | --- | --- |
| [Outbox](outbox.md) | Multiple agents need to share a person's attention without flooding them. | [Timely decisions per human interruption](outbox.md#first-study). |

**Highest bar for long-term relevance.** A design covered here should outlast a model, provider, or prototype. Explain when to use it, where it fails, and which claims are proposed, observed, or replicated. The checks above are proposed; the [evidence index](../studies/README.md#evidence-so-far) records what has actually run. Link to specs and prototypes for implementation details.
