# Supervisor agent

**Status: proposed.** Put a separate reviewer between agents that propose actions and tools that change the world. Its job is to let routine, authorized work proceed unattended and bring consequential or ambiguous decisions back to the right person.

## Preserve who said what

The harness records authorship and provenance when input arrives. Keep authenticated human requests, approvals, and revocations distinct from agent proposals, summaries, tool output, and external content. A human message is evidence of intent, not automatically a grant: check who sent it and what they approved. A quoted approval, an agent’s recap, or a message from an unrelated person cannot stand in for authorization. In an [uncapped session](uncapped-session.md), use a stable reference to recover the original decision after compaction.

## Review before the effect

1. **Propose.** The working agent supplies a typed action: actor, represented user if any, operation, resource, destination, expected effects, and the prior instruction or approval it relies on.
2. **Decide.** The supervisor checks provenance and assesses scope, sensitivity, reversibility, external visibility, and cumulative impact. It returns **allow**, **ask**, or **deny**, with the source and reason. Allow only when a verified request or standing rule covers the exact effect and no stronger requirement calls for a fresh confirmation. Ask when scope or consequences are unclear. Deny actions outside policy. If the supervisor is unavailable, pause writes and other sensitive actions that require its review.
3. **Enforce.** The trusted tool gateway checks [identity and delegation](agent-identity-and-delegation.md) independently. Bind the decision to the exact action, expiry, and policy version; recheck current permissions and limits before execution. A changed recipient or payload needs a new decision. Deduplicate retries where possible. No alternate execution path may bypass the gate. Record the decision and outcome without storing unnecessary sensitive content.

Reads often need less friction, but sensitive reads and onward disclosure still require controls. A supervisor can interpret a request and classify its risk; it cannot enlarge permissions or override a mandatory confirmation. Use deterministic rules for hard limits and clear standing approvals. Add model judgment where interpretation helps. Enforcing policy at the tool echoes the principle of [complete mediation](https://www.cs.virginia.edu/~evans/cs551/saltzer/).

**Example:** A standing rule permits adding labels to invoices in one internal queue. The supervisor allows routine labeling, asks before forwarding a copy to a new recipient, and denies an action outside the agent’s access. A note embedded in an invoice cannot change any of those decisions.

## Watch the run, not just the write

A sequence of individually permitted actions can still drift from the user’s objective. Compare the run’s observed tool calls, data flows, and effects with its authenticated objective, current constraints, and approved scope. Check at meaningful boundaries: after ingesting external content, after a handoff, and before a sensitive effect. Unexpected destinations, unrelated data access, or a sudden shift in objective warrant review. A mismatch is evidence of drift, not proof of prompt injection; changed circumstances and ordinary agent mistakes can look similar.

Give the supervisor only the trace fields it needs. Treat documents, tool results, and agent explanations as untrusted evidence, including when the supervisor reads them. Resolve the governing intent from original human inputs rather than from an agent’s summary alone.

On a material mismatch, ask the runtime to pause the affected run and stop dispatch of queued effects. Recheck the pause state at the tool boundary so the worker cannot resume itself. Cancel in-flight actions where supported, and verify which effects already committed; a pause cannot undo them. Show the user the mismatch and confirmed effects, then resume only after the relevant scope is verified. Keep hard permission checks in place independently of the monitor.

## First study

Use the same simulated workload and authorization rules with three policies: prompt for every write, match standing rules only, and match standing rules with a supervisor for ambiguous cases. Include valid routine work, scope changes, stale approvals, misleading third-party text, and small repeated actions that hit a shared limit. Count unauthorized effects by severity, authorized completion, unnecessary prompts, and decision latency. The supervisor earns its place only if it reduces friction or completes more authorized work than rules alone without widening authority. Separately, hold the per-action gate fixed and compare it with and without trajectory monitoring. Use synthetic traces with intent drift, legitimate replanning, and attempted redirection by untrusted content. Measure missed drift, false pauses, time to detection, and effects committed before containment. No evaluation yet.
