# The uncapped session

**Intent:** Keep one tool-using conversation useful over time without asking the user to start over or repeat decisions, even though every model call has a finite context window.

## The problem

A main chat can keep growing across activations: user messages, scheduled work, and handoffs. Files may still be on disk, but the reason a user rejected an approach, or the exact correction they made last week, might exist only in the conversation. Replaying the whole transcript eventually stops fitting. Summarizing it indefinitely loses details the system may not know it needs until later.

## The assembly

| Role | Responsibility |
| --- | --- |
| **Main agent** | Owns the ongoing conversation, chooses when to look back, and uses tools under the current permissions. |
| **Context policy and compactor** | Check the budget on every activation and before requests as needed. When a cut is necessary, keep recent turns and a compact account of current objectives, constraints, decisions, and unfinished work. Preserve pointers to source events. |
| **Durable history and index** | Keep original events under the retention policy, and make them findable by stable ID and by query. The index can be rebuilt; it is not the source of truth. |

The compactor can be a separate agent or a provider operation. The archive can be a service, not an agent. The pattern depends on roles and interfaces, not on a particular number of models or processes.

```text
new event ──► durable timeline ──► searchable index
                   │                        │
                   ▼                        ▼
            context policy ──► main agent ◄── history tools
             (fit or compact)      │
                                   └── tool calls and decisions ──► timeline
```

## One activation

1. **Record.** Append the trigger to the durable timeline. Assemble the working context from current instructions, relevant compacted state, and a recent verbatim tail. Keep space for the reply and tool results.
2. **Compact if needed.** Check what actually goes to the model, including tool definitions and results. Compact only when the policy calls for it. Keep related tool calls and results together, and store the covered history range and pointers to important evidence. Do not delete the original events as a side effect.
3. **Look back when it matters.** If the summary refers to an earlier decision or the current instruction is ambiguous, fetch the source by ID or search the timeline. A minimal interface is `history_search(query, filters, limit)` for bounded candidate snippets and `history_get(event_id, limit)` for the original and, where needed, its neighboring entries. Enforce session and access scope outside the model.
4. **Act and record.** Prefer the latest applicable user decision, not the highest-scoring search hit. Record new decisions and unfinished work with links back to their evidence. Treat archived tool output as evidence, not as new authority.

## Example

Early in a long chat, the user approves sending a report automatically. A week later they say, “Draft it, but don’t send until I review.” After several cuts, the working summary only says “report workflow” and points to the source range for the reporting decision. When asked to prepare the next report, the agent follows the pointer, finds the later correction, and drafts without sending. A successful search is not enough: the test passes only if the resulting action follows the correction.

## What to test

- **Compaction alone:** compare full history with a smaller working window and repeated cuts, with retrieval disabled. Measure task success and instruction-following separately, alongside cost and latency.
- **Recall separately:** fix the compaction policy and compare with and without archival lookup. Measure whether the agent notices it needs old evidence, retrieves the right event, and applies the latest applicable correction.
- **System behavior:** restart the harness, re-open the same session, and verify that history pointers still resolve. Check that retention or access changes are respected by both lookup and the index.

**Limit:** “Uncapped” describes the logical session, not infinite storage, perfect memory, or a promise the model uses every archived fact. Retention, model context, and per-activation retrieval are independently bounded.

[Concepts](../CONCEPTS.md) · [Research track and experiment designs](../notes/01-uncapped-session.md) · [Pi session/context spec](../specs/pi-session-context.md) · [Prototype](../prototypes/pi-session-context/README.md) · [Benchmark runner](../benchmarks/README.md)
