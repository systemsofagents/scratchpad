# Concepts

## Activation

A trigger (message, schedule, event, or handoff) makes work eligible. The harness decides whether to start an activation or steer work already underway. One activation is a bounded execution attempt and may span several model and tool calls. It has an attempt ID; it can expire, be canceled, or be replaced. A restart may resume a still-valid attempt or create a new one, but must not let a replaced attempt commit.

## Signal and intent

A **signal** is an input with a source and target: a message, reaction, voice turn, control in a generated UI, or an ambient event. **Intent** is the direction an authorized person meant to give within that scope. An observed change may call for replanning without changing the mandate. [Steering](chapters/interaction-agent.md) routes the signal to the right work and checks what it can change.

<a name="work-evidence-and-authority"></a>

## Agent and system

An agent can serve as the point of contact for a system of agents. A **representative** carries the conversation on the system’s behalf; a **visible orchestrator** exposes the work and lets a user steer a specific line. This is a distinction about the interface, not about whether coordination happens behind it. See [Representative or Orchestrator?](chapters/representative-or-orchestrator.md).

## Work, mandate, and accountability

A [commitment](chapters/commitments.md) or [shared exchange](chapters/shared-session.md) has an ID that outlives an attempt. A **mandate** records the outcome the work is meant to pursue and the constraints it must respect. **Accountability** identifies who owns the work, who may change its direction, and who checks it. [Oversight](chapters/supervisor-agent.md) checks the work against the current mandate; it cannot expand it.

## Authority

- **Identity:** Keep the actor distinct from the person or organization it represents. An authenticated message establishes who sent it, not what they can authorize.
- **Scope:** [Permissions and the standing authorization mask](chapters/agent-identity-and-delegation.md) bound what the actor may do. Approval covers a particular effect within those limits.
- **Shared state:** The [room journal](chapters/shared-session.md#room-exchange-activation) records what was said, by whom, and in what order; it does not establish that it is true. Room membership and read access do not grant authority to edit, disclose, or act outside the room.

## Evidence, fulfillment, and delivery

[Facts and assumptions](chapters/facts-and-assumptions.md) distinguish supported claims from provisional premises. **Fulfillment** means the promised outcome has the agreed supporting evidence, not merely that an attempt ended or an intermediate step succeeded. **Delivery** is a separate outcome with its own evidence: a message accepted for sending, a delivered message, and a message read by a person are different states. The [Outbox](chapters/outbox.md) manages proactive delivery without treating silence as consent.

## History, context, and retrieval

- **Durable history:** original events and their provenance, subject to retention and deletion.
- **Active context:** the bounded projection of instructions, tools, summaries, and events visible to one model call.
- **Archival retrieval:** locating and reopening evidence outside that projection. A pointer is not evidence, and availability does not mean the agent will look.

## Inference and the context budget

Distinguish the model limit, the harness working budget, and the compaction trigger. Count rendered input, including instructions, tool definitions and results, and cached tokens. Reserve capacity for generation, reasoning where counted, and tool-return growth. An early background trigger can hide latency; a hard limit needs a fallback.

## Compaction

Compaction replaces part of the working context with a smaller representation. Specify:

1. **Trigger:** when to cut and what happens on overshoot.
2. **Boundary:** what to replace; how much recent history to keep verbatim. Preserve tool exchanges and keep enforced permissions outside summaries.
3. **Representation:** a rolling brief, segmented summaries, or an opaque provider continuation. Carry forward corrections, constraints, and open work.
4. **Resume:** how to reconstruct the next request, validate the checkpoint, and locate original evidence.

Earlier cuts can save input tokens but add calls or cache misses. A longer verbatim tail keeps detail but reduces headroom.

## Effective context is measured

Advertised context is what fits. Effective context is how much history the system can still use without an unacceptable drop in task success or instruction-following. A result is specific to the tested workload, model, and policy. See the [compaction study](studies/01a-effective-context/README.md) and [Pi Durable explainer](explainers/pi-durable-sessions.md).
