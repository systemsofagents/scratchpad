# Steering

<a name="interaction-agent"></a>

**Status: proposed.** Keep people able to change the direction of work while agents carry it out. A steering signal can start work, adjust a running attempt, or stop it. A responsive interaction agent is one way to receive and route those signals.

A [representative](archetypes.md#three-starting-archetypes) can receive a correction while an orchestrator coordinates how it takes effect. Users may see more or less of the underlying work without changing who performs either role.

## Bind the signal to the work

- **Preserve its source and target.** Text, voice, reactions, and controls in generated UI can all carry direction. Record who or what emitted the signal, what it refers to, and the work, decision, or artifact version it targets. A reaction or button has only the meaning established for that specific message or control.
- **Distinguish observations from instructions.** A workspace revision or feed event can prompt replanning within the existing mandate. It does not grant authority. For a human direction, check the actor's scope and resolve ambiguous wording or a stale target before acting. Keep a record of which constraint changed and which work it affects.
- **Make corrections and stops effective during a run.** Record clear, authorized changes without waiting for the worker or the next conversation turn. Update or stop the affected attempt and enforce the current constraint at the point of action. Reject stale results or decisions when they no longer apply. Check what already happened before claiming a stop prevented it.

For example, a user says in voice, “Don’t send the brief yet,” while an older approval control is still visible. The stop takes effect for that work; pressing the stale control cannot revive the earlier approval. A notice that the brief changed can prompt a fresh review, not authorize publishing it.

## Treat latency as a design constraint

An **interaction agent** keeps direct conversation responsive while backend agents do longer work. Set an end-to-end budget, such as **under five seconds** from receiving a user message to the first useful reply reaching the user.

1. **Answer now** if the answer is ready or a bounded lookup can finish with time to spare. Ask one focused question if the answer determines what work should begin. A typing indicator or a generic acknowledgment does not count.
2. **Hand off longer work.** Give the backend a stable work ID, the objective, source signals, current constraints, intended audience, and applicable limits or approvals. Say work is underway only after the harness records a recoverable handoff.
3. **Enforce the deadline outside the model.** Reserve time to send the reply. Before the budget runs out, stop waiting on optional tools or workers and return a grounded answer, a confirmed handoff, or an honest blocker. The harness can render the fallback from recorded state.

Reserve capacity for direct turns and corrections even under background load. The user should not have to manage the backend or wait for a busy worker to take another turn.

## One conversation, many attempts

Route follow-ups to the existing work ID. Report whether it is queued, running, blocked, or resolved using recorded state. Return a verified result or actionable blocker to the intended conversation; use the [Outbox](outbox.md) when proactive updates compete for the same person's attention.

The [Feed](feed.md) screens ambient events for relevance; direct human directions do not wait behind it. [Commitments](commitments.md) keeps work alive across turns, the [Uncapped Session](uncapped-session.md) preserves access to earlier context, and [Oversight](supervisor-agent.md) checks work against the mandate and evidence. A signal can steer only within the authority of its source.

## First study

Compare a single blocking agent with the front-door/backend split on fast questions, long tool calls, and backend contention. Send a voice or text correction during active work, replay a stale approval control, and inject an ambient event that changes the plan but not the grant. Also test a failed handoff, a worker restart, and a late result from a replaced attempt. Measure median and p95 time to first useful reply, the share within five seconds, correction-to-enforcement latency, and verified completion. Count lost work, stale effects, and misleading acknowledgments separately.
