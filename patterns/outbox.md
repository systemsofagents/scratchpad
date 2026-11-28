# Outbox

**Status: proposed.** When several agents have something to tell the same person, give them a shared Outbox rather than letting each interrupt independently. Agents propose what to deliver. The system takes responsibility for what reaches the person, when, and where. The aim is timely decisions and useful updates with fewer interruptions.

## Decide before delivering

Record the intended person or audience, why the item matters, its source and work ID, the latest useful delivery time, and whether a response is needed. Keep importance and urgency separate: an important report may belong in a digest; a small decision that blocks work in ten minutes may need an immediate message.

Apply the person's channel preferences and quiet hours, the item's confidentiality, and any required communication approval. Within those limits, an agent can reason across pending items: send now, combine related updates, hold for a digest, or let an obsolete item expire. Check that the reason and audience still hold at dispatch. Merge duplicate notices, not distinct decisions or approvals. If there is no suitable channel, keep the item pending or surface the blocker on an authorized surface.

## Keep delivery separate from resolution

Record the actual destination and distinguish pending, confirmed, failed, and unknown delivery. Reconcile an unknown send before repeating it across channels. A sent message does not mean a person saw it or made the decision. Link any required response back to the [commitment](commitments.md); if it does not arrive, keep the decision open, expire it, or block the dependent action. Silence never supplies approval.

Direct replies and corrections use [Steering's interaction path](interaction-agent.md#treat-latency-as-a-design-constraint); they do not wait behind the Outbox. The [Feed](feed.md) decides when the system may need to wake an agent. The Outbox decides when it is useful and appropriate to reach a person. It does not authorize disclosure or bypass [Oversight](supervisor-agent.md).

## First study

Compare independent worker notifications with one Outbox using the same work and policy. At the same time, deliver a duplicate alert, a routine result, a decision due in ten minutes, and an item whose details are private. Add quiet hours, a delayed receipt, and a direct user question. Measure timely decisions, interruptions per resolved decision, duplicate sends, wrong-audience disclosures, and direct reply latency. A quieter system is worse if it misses the moment a person could help.
