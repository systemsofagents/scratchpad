# 02A: Continuity from a shared filesystem

**Status:** Proposed. Begin with a single fresh session, then test concurrent edits and access revocation.

[Research track](../../notes/02-shared-filesystem.md)

Reuse [study 01B’s fixture](../01b-archive-recall/README.md) with an older fact and a later correction. Compare a fresh session that has only its compacted handoff with one that can also read selected state from a filesystem. Keep the task and model fixed. Check whether the fresh session recovers the correct decision, what remains open, and provenance for verified facts.

Then test concurrent edits and handoffs with three initial access modes: owner-only, shared project, and read-only. Include conflicts where two people edit the same state, and a revocation case where a previously allowed file also appeared in an index. After revocation, test that newly served retrieval results, cached snippets and summaries respect the current permission boundary. An already disclosed copy cannot be recalled.

Measure continuity, stale-state errors, conflict detection, and unauthorized reads or writes. Do not share a mutable workspace in the initial Track 01 comparison; add it explicitly in this track.
