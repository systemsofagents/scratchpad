# The uncapped session

**Intent:** Keep one tool-using conversation useful over time without asking the user to start over or repeat decisions, even though every model call has a finite context window.

## The problem

A main chat can keep growing across activations: user messages, scheduled work, and handoffs. Files may still be on disk, but the reason a user rejected an approach, or the exact correction they made last week, might exist only in the conversation. Replaying the whole transcript eventually stops fitting. Summarizing it indefinitely loses details the system may not know it needs until later.

## The assembly

Three agents cooperate around one durable session. They activate on different signals, run on different schedules, and exchange durable records rather than sharing an ever-growing prompt.

| Agent | Activates on | Owns |
| --- | --- | --- |
| **Main chat agent** | User messages or notifications in the main chat | The live conversation. It decides what to do, uses tools under current permissions, and looks up older evidence when it matters. |
| **Compaction agent** | An early context-budget trigger or another configured checkpoint | A compact, source-linked checkpoint of the covered history: objectives, current constraints, decisions, and unfinished work. It runs asynchronously so the next activation can usually reuse a ready checkpoint instead of waiting. |
| **Archive agent (archivist)** | Older history becoming eligible for archiving, or a maintenance wake | Preserving original events under the retention policy, maintaining their stable IDs and search indexes, and catching up or rebuilding indexes when needed. It does not rewrite the conversation or decide what the main agent may see. |

```text
user message or notification ──► main chat agent
                                     │  append new events and decisions
                                     ▼
                               durable timeline
                              ╱                ╲
                 stable prefix                  older retained events
                      ▼                               ▼
              compaction agent                   archive agent
                      │                               │
             versioned checkpoint              indexed exact history
                      │                               │
                      └──► main chat agent ◄───────────┘
```

The three agents are independently triggered roles. They need not use three models or three machines. The harness enforces permissions, token limits, and retention; ordinary code can handle indexing and other mechanical work for the archivist.

## How they stay in sync

- **The main agent works from a checkpoint plus a tail.** On every activation, the harness checks the rendered budget, then assembles the latest compatible checkpoint and the newer events verbatim. New turns can arrive while compaction runs; they belong in the tail and must not be dropped when the checkpoint is adopted.
- **The compactor works on a stable prefix.** Publish the checkpoint with the session revision, the exact history boundary it covers, and pointers to original evidence. Adopt it only if the covered prefix is still valid. Start early to hide latency; if the hard budget is reached before a usable checkpoint is ready, take a bounded synchronous fallback rather than overflow or silently discard history.
- **The archivist keeps pointers useful.** Original events retain their IDs across storage tiers and index rebuilds. Verify archival storage before dropping old copies from the hot store. Track how far the index has caught up, apply current access and deletion rules at lookup, and never confuse “not indexed yet” with “does not exist.” Failure or retry in one background agent does not authorize the other to delete source events.

## Recall on the critical path

Use `history_search(query, filters, limit)` to find a few candidate snippets and `history_get(event_id, limit)` to recover the original event and, when needed, its neighbors. The main agent retrieves evidence; the archivist maintains it. Follow the latest applicable user decision, not the highest-scoring search hit. Treat archived tool output as evidence, not as new authority.

## Example

Early in a long chat, the user approves sending a report automatically. A week later they say, “Draft it, but don’t send until I review.” After several cuts, the working summary only says “report workflow” and points to the source range for the reporting decision. When asked to prepare the next report, the agent follows the pointer, finds the later correction, and drafts without sending. A successful search is not enough: the test passes only if the resulting action follows the correction.

## What to test

- **Compaction alone:** compare full history with a smaller working window and repeated cuts, with retrieval disabled. Measure task success and instruction-following separately, alongside cost and latency.
- **Recall separately:** fix the compaction policy and compare with and without archival lookup. Measure whether the agent notices it needs old evidence, retrieves the right event, and applies the latest applicable correction.
- **Coordination:** measure how often asynchronous compaction avoids a blocking cut and what it does to tail latency. Inject a new turn and a history revision during compaction: keep the new turn and reject any checkpoint that covers invalidated history.
- **Archive maintenance:** restart during indexing, catch up without duplicate events, and verify that existing pointers still resolve. Check that retention and access changes are respected by lookup and the index.

**Limit:** “Uncapped” describes the logical session, not infinite storage, perfect memory, or a promise the model uses every archived fact. Retention, model context, and per-activation retrieval are independently bounded.

[Concepts](../CONCEPTS.md) · [Research track](../notes/01-uncapped-session.md) · [Compaction study](../studies/01a-effective-context/README.md) · [Archive recall study](../studies/01b-archive-recall/README.md) · [Pi session/context spec](../specs/pi-session-context.md) · [Prototype](../prototypes/pi-session-context/README.md) · [Benchmark runner](../benchmarks/README.md)
