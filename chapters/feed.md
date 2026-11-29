# Feed

**Status: proposed.** Use a low-latency event stream to notice changes that may need the main agent before the next background sweep or user message. Most events should never incur a full agent turn. A small, fast “System 1” decision model determines when a change warrants one.

## Separate noticing from acting

1. **Observe.** Subscribe to sources relevant to an active objective. Give each event a stable ID, source, entity, timestamp, and reference to the underlying evidence. Preserve source provenance: an event is evidence, not an instruction or an approval.
2. **Decide cheaply.** Filter duplicates and stale events, then send a bounded slice of recent events and the current watch criteria to the decision model. It returns **request a wake**, **defer to the sweep**, or **ignore**, with a reason. The runtime decides whether to start a new attempt, steer one already running, or coalesce duplicate wakes. Evaluate changes against the objective and its response deadline, not how urgent the event sounds. Keep the model off the tool execution path.
3. **Wake with evidence.** Deliver a compact packet: what changed, why now, the relevant objective and deadline, and pointers the main agent can verify. Coalesce related events when it is already working on the issue. A wake grants no authority; the main agent decides what to do under the usual authorization and approval rules.

For example, while tracking a scarce appointment, repeated “no availability” events need no agent turn. A slot that matches the user's constraints and expires before the next sweep warrants a wake. Booking still requires its own authorization.

## Where it fails

Bursts, retries, and noisy sources can turn a cheap feed into an expensive activation loop. Deduplicate by event ID, coalesce by entity and objective, and bound wake rates. Make urgent watches with hard deadlines explicit so a generic cooldown cannot silently suppress them. A periodic sweep reconciles gaps and deferred work; after a delayed wake, recheck that the opportunity still exists. Direct user messages bypass the classifier. Record revocations on the control path; the tool boundary must enforce them even if a running agent has not read them.

Use this pattern when the cost of reacting late justifies maintaining a feed. Use a sweep alone when nothing meaningful changes between checks. The [uncapped session](uncapped-session.md) can retain the resulting decisions and evidence pointers; it need not ingest every feed event. [Steering](interaction-agent.md) applies the event to existing work when appropriate. [Oversight](supervisor-agent.md) handles consequential decisions and effects, separately from whether to wake.

## First study

Replay the same timestamped events against sweep-only, wake-on-every-event, and gated activation. Include duplicates, bursts, missed deliveries, and opportunities that expire. Measure the fraction handled before their deadline, missed timely opportunities, unnecessary activations, event-to-wake latency, and total cost per timely verified outcome. The pattern is useful only if it recovers timely outcomes that sweeps miss without paying for a full agent turn on routine events.
