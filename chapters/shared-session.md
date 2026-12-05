# Shared Session

<a name="the-shared-session"></a>

**Status: proposed.** A shared session gives people and agents a common record of their work. Sharing a session does not mean sharing all context, attention, or authority. [Ambion provides a working example](#what-ambion-contributes).

## Room, exchange, activation

- **Room:** the long-lived goal, roster, ordered journal, and links to shared artifacts. Joining a room, being present, and having permission to act are different things.
- **Exchange:** one local piece of work within the room, with a starting event and an explicit end. Start with one active exchange per room. A correction steers the current exchange; unrelated work gets a separate room or an explicitly queued exchange. Record who initiated the work, who can change direction, and who should receive the result. When authorized people disagree, surface the conflict rather than letting message order settle authority.
- **Activation:** a bounded [execution attempt](../CONCEPTS.md#activation), with its own attempt ID, trigger, context snapshot, and time-limited right to contribute. Replacing an attempt does not change the exchange ID. Many activations may run in parallel. Completion of the exchange means work has settled, not necessarily that the goal was achieved. Keep silence, success, failure, cancellation, and exhaustion distinguishable.

The runtime stamps human, agent, and host provenance. The journal is the authoritative room record of what was said, by whom, and in what order. Each agent gets a view scoped to its current access. A summary, linked artifact, or recall tool must not expose material the recipient cannot read. A summary cannot replace the journal or override a newer applicable correction. Store artifacts in an appropriate workspace and cite stable references; keep detailed traces separate and access-controlled.

## What the room must decide

| Decision | Starting rule |
| --- | --- |
| **Delivery** | Acknowledge after durable append, not after the recipient reads or responds. Use a stable request key tied to the original payload so retries after an ambiguous timeout do not duplicate messages. For reconnect, merge live notifications with catch-up reads from a saved cursor. |
| **Visibility** | Separate who can read a message, who it addresses, and who it wakes. An addressed message in a shared room is not private. Start with one room-wide audience; use a separate access-controlled room for private consultation. Enforce scope on links, attachments, recall, summaries, traces, and model input too. |
| **Activation** | Use explicit attention rules: direct assignment, opt-in broadcast, and selected system events. Presence alone is not a request. Steer an eligible busy agent with new context rather than waking a second ordinary turn. Require an acknowledgment of what context was actually consumed. Allow silence. Persist scheduled work separately from the live exchange; bound fan-out, retries, spend, and elapsed time. |
| **Locking and freshness** | Serialize short journal commits, not whole model turns. Use a claim with an expiry and a fence against stale workers. Bind a contribution to the context it used. If a newer relevant correction landed, return the missing context and require a new decision before accepting the contribution. Protect shared artifacts separately with a narrow resource lock or a revision check; do not hold either across inference. |
| **Effects and authority** | An accepted message or valid lease is not permission to change an external system. Reject a replaced attempt at both journal commit and tool dispatch. Recheck actor, delegation, and the latest applicable constraint before the effect. If an earlier external request may have committed, reconcile its outcome before retrying; use a tool-level idempotency key where supported. Cancellation can prevent later commits, but it cannot undo a completed external effect. |

## A correction during work

A human asks for a release brief. A researcher and an editor work in parallel. The human then says to omit a sensitive item. The room records the correction and steers both agents. If the editor tries to post a room message from the old view, the room rejects the stale contribution. The working notes stay in the workspace; the room keeps the accepted discussion and its artifact references. A separate effect gate still checks the actual audience before sending the brief anywhere.

## What Ambion contributes

At [the reviewed Ambion revision](https://github.com/ambionframework/ambion/blob/0f871a1b52b90025f28d706a6015af7f958133c2/docs/room.md), the room folds one ordered journal into participants, roster, pending wakes, leases, and exchange state. Its ordinary speech commits check the journal's current end against `readThrough`; the narrower “relevant correction” rule above is a research option, not Ambion's current rule. Ambion separates durable delivery from live publication, addresses messages without creating private channels, and reuses a seat's vendor session within an exchange without making it the room's source of truth. Its resource queue is independent of room freshness. See the [source map and proposed study](../studies/04a-shared-session/README.md) for what the implementation does and does not guarantee.

Combine this pattern with [uncapped sessions](uncapped-session.md) when context grows, [Identity and Delegation](agent-identity-and-delegation.md) for who can act and on whose behalf, and [Oversight](supervisor-agent.md) for consequential decisions, claims, and effects.
