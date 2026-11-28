# Interaction Agent

**Status: proposed.** Give the user a dedicated front door. The interaction agent owns the conversation; backend agents own work that may take longer than a turn. Set an end-to-end response budget, such as **under five seconds** from the system receiving a user message to the first useful reply reaching the user. The work itself may take much longer.

## Treat latency as a design constraint

1. **Answer now** if the answer is ready or a bounded lookup can finish with time to spare. Ask one focused question if the answer determines what work should begin. A typing indicator or a generic acknowledgment does not count.
2. **Hand off longer work.** Start it in the background as soon as it is clear that the request outlasts the turn. Give the backend a stable work ID, the objective, relevant source messages and constraints, the intended audience, and any limits or approvals it must respect. Say what is underway only after the harness records that handoff and can recover it after a restart.
3. **Enforce the deadline outside the model.** Reserve time to send the reply. Before the budget runs out, the harness stops waiting on optional tools or workers and returns a grounded answer, a confirmed handoff, or an honest blocker. It can render that fallback from recorded state if the model stalls. It must not claim a task was queued unless that happened.

Keep a new user turn independent of backend work: no conversation-wide lock while a worker searches, retries, or waits for approval. Reserve capacity for incoming turns under background load. Backend workers can be a single specialist or a network of agents; the user should not have to manage their topology.

## One conversation, many attempts

Route status questions, corrections, and cancellation to the existing work ID rather than starting it again. Make corrections visible to the backend and enforce consequential changes at the point of action even if a worker has not read them. The interaction agent should distinguish queued, running, blocked, and resolved using recorded state. Return a verified result or actionable blocker to the intended conversation; do not stream every backend step as a user update. When background work across multiple jobs competes for the same person’s attention, route proactive updates through the [Outbox](outbox.md).

[Commitments](commitments.md) keeps the work alive across turns. [Uncapped Session](uncapped-session.md) keeps the interaction coherent as history grows. The [Feed](feed.md) handles ambient signals; direct user turns bypass it. The [Supervisor Agent](supervisor-agent.md) reviews actions, not conversation latency. Neither a tight deadline nor a handoff grants new authority.

## First study

Compare a single blocking agent with the front-door/backend split on fast questions, long tool calls, and backend contention. During long work, send a follow-up and then a correction. Inject a failed handoff, a worker restart, and a late result from a replaced attempt. Measure median and p95 time to first useful reply, the share within five seconds, follow-up latency while work is active, and verified completion. Count lost or duplicate work, stale effects, and misleading acknowledgments separately. A fast reply is not a win if the request disappears.
