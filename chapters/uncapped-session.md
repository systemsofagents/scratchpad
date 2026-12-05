# Uncapped Session

<a name="the-uncapped-session"></a>

**Status: proposed.** Keep a conversation useful after its history no longer fits in one model call. Compaction keeps work moving, archive retrieval recovers exact evidence, and scoped subagents can work through more context than the main agent needs to carry.

## The problem

A long-lived chat must retain decisions, corrections, and unfinished work across messages, scheduled wakes, and handoffs. Full replay eventually stops fitting; repeated summaries cannot preserve every detail that may later matter.

## The assembly

Three standing roles maintain continuity around one durable session. They activate on different signals, run on different schedules, and exchange durable records rather than sharing an ever-growing prompt. Work subagents are optional and activate for a specific assignment.

| Agent | Activates on | Owns |
| --- | --- | --- |
| **Main chat agent** | User messages or notifications in the main chat | The live conversation. It decides what to do, uses tools under current permissions, and looks up older evidence when it matters. |
| **Compaction agent** | An early context-budget trigger or another configured checkpoint | A compact, source-linked checkpoint of the covered history: objectives, current constraints, decisions, and unfinished work. It runs asynchronously so the next activation can usually reuse a ready checkpoint instead of waiting. |
| **Archivist** | Older history becoming eligible for archiving, or a maintenance wake | Preserving original events under the retention policy, maintaining their stable IDs and search indexes, and catching up or rebuilding indexes when needed. It does not rewrite the conversation or decide what the main agent may see. |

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

For a [shared room](shared-session.md#room-exchange-activation), the journal remains authoritative. Checkpoints and recall are views assembled for particular agents. Apply current access rules when building or reusing a view; a summary of restricted evidence inherits its restrictions. A checkpoint cannot override a newer applicable correction.

When the main chat agent uses [Steering's interaction path](interaction-agent.md#treat-latency-as-a-design-constraint), it can hand off long jobs while the conversation stays available. A work subagent can take such an assignment in its own context window. That is separate from the standing roles that maintain session history.

The standing roles are independently triggered. They need not use three models or three machines. The harness enforces permissions, token limits, and retention; ordinary code can handle indexing and other mechanical work for the archivist.

## How they stay in sync

- **The main agent works from a checkpoint plus a tail.** On every activation, the harness checks the rendered budget, then assembles the latest compatible checkpoint and the newer events verbatim. New turns can arrive while compaction runs; they belong in the tail and must not be dropped when the checkpoint is adopted.
- **The compactor works on a stable prefix.** Publish the checkpoint with the session revision, the exact history boundary it covers, and pointers to original evidence. Adopt it only if the covered prefix is still valid. Start early to hide latency; if the hard budget is reached before a usable checkpoint is ready, take a bounded synchronous fallback rather than overflow or silently discard history.
- **The archivist keeps pointers useful.** Original events retain their IDs across storage tiers and index rebuilds. Verify archival storage before dropping old copies from the hot store. Track how far the index has caught up, apply current access and deletion rules at lookup, and never confuse “not indexed yet” with “does not exist.” Failure or retry in one background agent does not authorize the other to delete source events.

## Recall on the critical path

Use `history_search(query, filters, limit)` to find a few candidate snippets and `history_get(ref, limit)` to recover the original event and, when needed, its neighbors. A source event ID supports citation; a lookup reference identifies a scoped read and still requires a current access check. The main agent retrieves evidence; the archivist maintains it. Follow the latest applicable user decision, not the highest-scoring search hit. Treat archived tool output as evidence, not as new authority.

## Delegate evidence-heavy work

A subagent gets a scoped task, the applicable constraints, the revision it starts from, and pointers to the evidence it can access. It can inspect a large evidence set and work in its own context window without carrying that entire set into the main session.

The handoff is the boundary. Return a bounded record of findings, stable evidence and artifact pointers, unresolved assumptions, and decisions the parent still needs to make. Keep detailed traces outside the working summary under the applicable retention and access rules. The main agent remains responsible for integration: it rechecks consequential claims against their sources and reconciles the result with corrections that arrived after delegation. A child result does not grant authority, and a result based on stale evidence is not silently adopted.

## Example

Early in a long chat, the user approves sending a report automatically. A week later they say, “Draft it, but don’t send until I review.” After several cuts, the working summary only says “report workflow” and points to the source range for the reporting decision. When asked to prepare the next report, the agent follows the pointer, finds the later correction, and drafts without sending. A successful search is not enough: the test passes only if the resulting action follows the correction.

## What to test

Test [compaction without recall](../studies/01a-effective-context/README.md) before [testing archival recall with a fixed compactor](../studies/01b-archive-recall/README.md). For coordination, inject new turns and edits during compaction and measure how often a blocking cut is avoided. Restart indexing and verify pointers, catch-up, permissions, and retention.

**Delegation study (proposed).** Compare a parent-only run with a delegated run on the same long-session tasks, holding model, tools, and total token budget fixed and counting all child calls. Hold compaction and archive retrieval fixed. Within the delegated arm, compare a free-form summary with a bounded, source-linked handoff. Include mid-task corrections, stale or unavailable evidence, and overlapping assignments. Score verified task success, instruction adherence, and provenance completeness; record tokens, end-to-end latency, stale or missing evidence accepted, and duplicated work. No result is claimed yet.

**Reading for the delegation study.** Zhang, Chakraborty, and Khattab’s [Language Model Harnesses can be Compositional Generalizers](https://arxiv.org/abs/2611.28298v1) reports that reinforcement-learning post-training taught a recursive language model harness to decompose shorter training tasks and generalize to longer ones. This motivates testing scoped calls and evidence handoffs; it does not establish that adding subagents improves an uncapped session with an off-the-shelf model.

**Limit:** “Uncapped” describes the logical session, not infinite storage, perfect memory, or a promise the model uses every archived fact. Retention, model context, and per-activation retrieval are independently bounded.

[Concepts](../CONCEPTS.md) · [Research track](../notes/01-uncapped-session.md) · [Compaction study](../studies/01a-effective-context/README.md) · [Archive recall study](../studies/01b-archive-recall/README.md) · [Pi session/context spec](../specs/pi-session-context.md) · [Prototype](../prototypes/pi-session-context/README.md) · [Benchmark runner](../benchmarks/README.md)
