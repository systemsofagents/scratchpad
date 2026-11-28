# Oversight

<a name="supervisor-agent"></a>

**Status: proposed.** Assign a separate role to check that work stays true to its mandate and that consequential decisions, claims, and effects are supported. A human, an agent, or both can provide oversight. The working agent should not be the only judge of whether it stayed in scope or delivered the result.

## Preserve who said what

The harness records authorship and provenance when input arrives. Keep authenticated human requests, approvals, and revocations distinct from agent proposals, summaries, tool output, and external content. A human message is evidence of intent, not automatically a grant: check who sent it and what they approved. A quoted approval, an agent’s recap, or a message from an unrelated person cannot stand in for authorization. In an [uncapped session](uncapped-session.md), use a stable reference to recover the original decision after compaction.

## Review decisions, claims, and effects

Review at the points where people or systems will rely on the result: a consequential decision, a claim that work is complete, or an external effect. Check the current mandate and supporting evidence. For a completion claim, compare the [commitment's fulfillment criteria](commitments.md#match-the-evidence-to-the-promise) with what was verified. If the evidence is insufficient, report the gap rather than presenting the claim as confirmed. Keep the review scoped to the material risk.

## Review before the effect

1. **Propose.** The working agent supplies a typed action: actor, represented user if any, operation, resource, destination, expected effects, and the prior instruction or approval it relies on.
2. **Decide.** The supervisor checks provenance and assesses scope, sensitivity, reversibility, external visibility, and cumulative impact. It returns **allow**, **ask**, or **deny**, with the source and reason. Allow only when a verified request or standing rule covers the exact effect and no stronger requirement calls for a fresh confirmation. Ask when scope or consequences are unclear. Deny actions outside policy. If the supervisor is unavailable, pause writes and other sensitive actions that require its review.
3. **Enforce.** The trusted tool gateway checks [identity and delegation](agent-identity-and-delegation.md) independently. Bind the decision to the exact proposed effect, expiry, and policy version. Recheck current permissions, revocations, and the standing authorization mask independently before execution, even if the supervisor allowed the action. A changed recipient or payload needs a new decision. Deduplicate retries where possible. No alternate execution path may bypass the gate. Record the decision and outcome without storing unnecessary sensitive content.

Reads often need less friction, but sensitive reads and onward disclosure still require controls. A supervisor can interpret a request and classify its risk; it cannot enlarge permissions or override a mandatory confirmation. Use deterministic rules for hard limits and clear standing approvals. Add model judgment where interpretation helps. Enforcing policy at the tool echoes the principle of [complete mediation](https://www.cs.virginia.edu/~evans/cs551/saltzer/).

**Example:** A standing rule permits adding labels to invoices in one internal queue. The supervisor allows routine labeling, asks before forwarding a copy to a new recipient, and denies an action outside the agent’s access. A note embedded in an invoice cannot change any of those decisions.

## Watch the run, not just the write

A sequence of individually permitted actions can still drift from the user's objective. In the background, audit plans, observed tool calls, data flows, and effects against the current mandate. Check at meaningful boundaries: after ingesting external content, after a handoff, before a sensitive effect, or when results repeatedly miss the goal. Send actionable feedback to the worker or accountable owner. Unexpected destinations, unrelated data access, or a sudden shift in objective warrant review. A mismatch is evidence of drift, not proof of prompt injection; changed circumstances and ordinary agent mistakes can look similar.

Give the supervisor only the trace fields it needs. Treat documents, tool results, and agent explanations as untrusted evidence, including when the supervisor reads them. Resolve the governing intent from original human inputs rather than from an agent’s summary alone.

On a material mismatch, ask the runtime to pause the affected run and stop dispatch of queued effects. Recheck the pause state at the tool boundary so the worker cannot resume itself. Cancel in-flight actions where supported, and verify which effects already committed; a pause cannot undo them. Show the user the mismatch and confirmed effects, then resume only after the relevant scope is verified. Link the finding and disposition to the work and mandate version so they can be reviewed later. Oversight can recommend a course correction, but changes to intent or authority still follow [Steering](interaction-agent.md) and the applicable permission checks. Keep hard permission checks in place independently of the monitor.

## Use fast checks and selective reasoning

A supervisor agent can implement part of the oversight role. Use three layers where needed:

1. **Deterministic policy** checks permissions, destination rules, and mandatory confirmations. A rule that forbids a transfer cannot be overridden by a classifier or an LLM.
2. **Small decision models** cheaply classify proposed effects and trace events for signals such as sensitive data, an external recipient, or a mismatch with the task. Use their output to route reviews or pause uncertain transfers. A low-risk score never supplies missing permission.
3. **A general-purpose LLM** reviews ambiguous cases against the original user instruction and a scoped trace. It sees only the evidence needed for that decision, treats retrieved text as data, and has no credentials to perform the proposed action. If it cannot verify scope, it asks or holds.

## Check data before it leaves

A read and a disclosure are separate decisions. Permission to read a private record does not imply permission to send it to a recipient, share it with another agent, or include it in a tool request or public reply. Identify protected data at the source where possible and carry those labels through summaries and transformations. At the output boundary, check the actual payload, recipient or service, and purpose against the grant; do not rely on the worker's description of what it plans to send. Route supported outputs through the same enforcement point. If sensitivity or destination is unresolved, hold the transfer. Apply the same controls to any data shown to an external review model. Monitoring can catch additional cases, but coverage depends on which output paths the runtime actually controls.

## First study

Use the same simulated workload and authorization rules with three policies: prompt for every write, match standing rules only, and match standing rules with a supervisor for ambiguous cases. Include valid routine work, scope changes, stale approvals, misleading third-party text, and small repeated actions that hit a shared limit. Count unauthorized effects by severity, authorized completion, unnecessary prompts, and decision latency. Include an agent that claims a release is live based only on a push receipt; review should leave the claim unconfirmed until there is evidence from the live destination. The supervisor earns its place only if it reduces friction or completes more authorized work than rules alone without widening authority. Separately, hold the per-action gate fixed and compare it with and without trajectory monitoring. Use synthetic traces with intent drift, legitimate replanning, and attempted redirection by untrusted content. Measure missed drift, false pauses, time to detection, and effects committed before containment. For outbound data, compare rules only, rules with a fast classifier, and the cascade with selective LLM review. Use synthetic, labeled transfers with both authorized sharing and transfers outside the grant. Report unauthorized disclosures by severity, legitimate transfers blocked or delayed, escalation rate, p95 latency, and review cost. No evaluation yet.
