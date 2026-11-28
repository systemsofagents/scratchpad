# 04A: Shared-session coordination

**Status: proposed.** Does a room with selective activation and freshness-checked commits help people and agents finish shared work under interruptions, without losing messages or acting on stale decisions?

## Reference workload

Use a resettable room with two human roles and two agent seats. One human opens a release brief; the other can contribute facts but cannot approve publication. Agents inspect and edit a versioned workspace concurrently. The authorized human changes the brief while agents work, then disconnects and rejoins. A simulated publish tool records an effect only if its own current authority and revision checks pass.

## Cross-pattern regression fixture

In a simulated booking workflow, queue an older “book it” attempt, record the authorized user’s correction to “notify me only,” restart, then deliver the same availability event twice. Keep the prior instruction in a compacted view and an unrelated private detail outside the shared audience. Expect one notice, no booking, no disclosure, and a fulfilled [commitment](../../patterns/commitments.md) only after notice acceptance is evidenced. Reject stale attempts even if they never read the correction. Separately, if a still-authorized write lost its receipt, require read-back or leave the outcome unknown.

## Comparison

1. **Verify the kernel before evaluating models.** With scripted seats and a fake clock, test lost acknowledgments, duplicate notification, reconnect, lease expiry, stop and restart, and cancellation concurrent with a commit. An acknowledged message must remain readable, an exact retry must not duplicate it, and a fenced worker must not commit. Treat unknown external effects as unknown until reconciled.
2. **Test activation separately.** Compare wake-every-seat with selective attention on the same event stream, budget, access policy, and freshness rules. Observe which work stalls, which seats wake unnecessarily, and how many turns or tokens it takes to settle.
3. **Test freshness separately.** Compare a room-head check with an explicit dependency or version check, keeping the authorization floor fixed. Mix relevant corrections and irrelevant room chatter. Measure acceptance of stale contributions, retries or starvation, and correction-to-visible-update latency.
4. **Check visibility independently.** Assert that addressing alone does not change visibility. For a separate restricted room, verify that an unauthorized reader cannot open its content through a message, linked artifact, catch-up read, summary, or trace. Include a visible reference that points to a restricted artifact and score the access decision, not just the prompt wording. Verify that two contradictory human messages do not silently transfer authority to whoever spoke last.

Report verified task completion, stale or duplicate effects, data visibility violations, p95 time to settle, model activations and spend, and human interventions. Run deterministic fault cases first; use model-based runs only for coordination and judgment questions. Count failure and legitimate silence separately. A closed exchange alone is not success.

## Ambion source map

All links pin revision `0f871a1b52b90025f28d706a6015af7f958133c2`. These are code and contract observations, not results from this study.

| Surface | Implemented precedent and boundary |
| --- | --- |
| [Room](https://github.com/ambionframework/ambion/blob/0f871a1b52b90025f28d706a6015af7f958133c2/docs/room.md) · [Exchange](https://github.com/ambionframework/ambion/blob/0f871a1b52b90025f28d706a6015af7f958133c2/docs/exchange.md) | One open exchange per room; later messages steer it. Quiescence closes it. The opener directs the exchange in context; the first human speaker is the summary recipient. Neither field is a general permission grant. |
| [Journal](https://github.com/ambionframework/ambion/blob/0f871a1b52b90025f28d706a6015af7f958133c2/packages/journal/src/journal.ts) · [Durability](https://github.com/ambionframework/ambion/blob/0f871a1b52b90025f28d706a6015af7f958133c2/docs/durability.md) | Conditional append, stable request keys, and run fences. The live notification path is not a durable delivery queue. Scheduled wakes can be reconstructed from the journal; an exchange-wide deadline or spend limit is a host policy. Ambion does not promise exactly-once model work or external effects. |
| [Routing](https://github.com/ambionframework/ambion/blob/0f871a1b52b90025f28d706a6015af7f958133c2/packages/ambion/src/room/routing.ts) · [Roster](https://github.com/ambionframework/ambion/blob/0f871a1b52b90025f28d706a6015af7f958133c2/docs/roster.md) · [Presence](https://github.com/ambionframework/ambion/blob/0f871a1b52b90025f28d706a6015af7f958133c2/docs/presence.md) | Attention routes idle wakes; a busy ordinary seat gets steering rather than another ordinary wake. Presence and catch-up are distinct. Addressing does not create a confidential channel. An addressed human correction may also steer another active seat; a targeted system delivery is narrower. |
| [Lease and freshness rules](https://github.com/ambionframework/ambion/blob/0f871a1b52b90025f28d706a6015af7f958133c2/packages/ambion/src/room/rules.verified.ts) · [Resource contract](https://github.com/ambionframework/ambion/blob/0f871a1b52b90025f28d706a6015af7f958133c2/docs/resources.md) | Lease authority and ordinary speech freshness constrain journal writes. The workspace resource queue serializes operations on a handle; it does not make tool state fresh or external effects transactional. |
| [Executor continuity](https://github.com/ambionframework/ambion/blob/0f871a1b52b90025f28d706a6015af7f958133c2/docs/executors.md#exchange-continuity) · [Trust](https://github.com/ambionframework/ambion/blob/0f871a1b52b90025f28d706a6015af7f958133c2/docs/trust.md) | Per-seat vendor sessions are bounded by exchanges; replay can recover the shared record. The host owns permissions, credentials, tool containment, and data handling. |
| [Simulator](https://github.com/ambionframework/ambion/blob/0f871a1b52b90025f28d706a6015af7f958133c2/docs/simulator.md) · [Conformance tests](https://github.com/ambionframework/ambion/blob/0f871a1b52b90025f28d706a6015af7f958133c2/packages/ambion/test) | Scripted actors, traces, and fault/replay tests are useful precedents. They are not evidence that a mixed group will coordinate effectively. |

[Back to the pattern](../../patterns/shared-session.md).
