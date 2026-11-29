# 01B: Recovering decisions from archived history

**Status:** Planned. Run after freezing the compaction policy and workload from 01A.

[Research track](../../notes/01-uncapped-session.md) · [Uncapped session pattern](../../chapters/uncapped-session.md) · [Benchmark runner](../../benchmarks/README.md)

Freeze the workload and compactor selected in [01A](../01a-effective-context/README.md). The primary comparison is the same compaction policy **with and without bounded recall**. A diagnostic arm that receives the exact source evidence estimates how much failure is due to discovery rather than interpretation. Compare a different compactor separately.

Use an old decision superseded by a later correction. After both leave working context, require the agent to act and cite the original. Vary age, update count, and distance from the correction.

### Start with evidence navigation, not another memory summary

Store a timeline with stable IDs, ordering, branch ancestry, authorship, and recorded time. Keep tool calls and results together. Start with chronology and a rebuildable [SQLite FTS5](https://www.sqlite.org/fts5.html) text index. Enforce branch, permission, delete, and trim rules before scoring or returning hits. Keep source entries, distinguish record time from effective time, and preserve explicit supersession.

Begin with the two read-only tools already sketched in the [session context spec](../../specs/pi-session-context.md):

- **`history_search(query, after?, before?, limit?, cursor?)`** returns short excerpts, citeable source event IDs, scoped lookup handles, source/role and recorded time. The harness binds branch scope, pages results, and bounds result size. Use the optional date range only when it follows from the request; if a narrow search is empty, relax it or try alternate terms.
- **`history_get(ref, before?, after?, max_tokens?)`** opens the original entry plus bounded neighbors or the corresponding tool exchange. A source ID is for citation, not access. Resolve the scoped handle and recheck current access on every read. Return source IDs, provenance, and explicit truncation. A search hit is a lead, not authority to act. Find the correction or effective state before using an old decision; cite the original rather than the snippet.

### What to test

- **Need vs. discovery vs. use:** use the primary pair and the diagnostic arm above. Log whether the agent recognized the gap, located the right episode, opened the original, and used it correctly. A good search score cannot compensate for not searching or for applying obsolete information.
- **Historical vs. current truth:** use the same interleaved episode to ask what was agreed at the time, what changed, and what should be done now. Include unrelated episodes with near-identical wording, delayed corrections, and unanswerable controls. Score original evidence coverage, action correctness, stale-action and abstention errors, retrieved tokens, tool calls and latency.
- **Add structure only to solve a measured miss:** lexical/time-filtered search is the baseline. Compare semantic or hybrid search when paraphrases are missed; expand around turns when an isolated hit drops the governing constraint; try event-time or explicit supersession index when temporal reasoning fails. Keep the original timeline as the source for all variants.

### Closest prior work on recall

- [MemGPT](https://arxiv.org/html/2310.08560#S2) separates searchable original interaction history from a writable archive and lets the model choose when to retrieve. It is the closest precedent for the tool model, but its recall QA does not measure correction-sensitive actions in a branching, durable session.
- [LongMemEval](https://arxiv.org/html/2410.10813v2#S5) separates indexing, retrieval, and reading, and tests knowledge updates, temporal reasoning, and abstention. Adding inferred time ranges helped retrieval with a stronger query model but not consistently with a smaller one. Adapt the temporal and update subsets; its answer accuracy is not a measure of whether an agent elects to search during work.
- [SCALE-QA, EMNLP 2026](https://aclanthology.org/2026.emnlp-main.1550/) is the closest workload: relevant constraints are buried among unrelated topics in one flat thread. Episode reconstruction improved accuracy by 5.6–17.6 percentage points over the authors' strongest corresponding baselines across three backends. The benchmark uses multiple-choice decisions; test the same ideas with real search/open calls and executable actions.
- [Chronos](https://arxiv.org/html/2603.16862#S3) separates original turn time from extracted event time and gives the agent tools to search both views. [Zep/Graphiti](https://arxiv.org/html/2501.13956) goes further with fact-validity intervals alongside record time. These are later options if chronology and original-turn retrieval fail, not reasons to start with a knowledge graph.
