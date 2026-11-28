# 03A: Guided search at equal spend

**Status:** Proposed. Reuses a correction-sensitive environment from 01B.

[Research track](../../notes/03-search-and-hill-climbing.md)

Reuse [01B’s correction fixture](../01b-archive-recall/README.md) in a resettable calendar simulator. Grade the authorized edit, unrelated entries, cited source, and event log using a frozen checker. Include a missing-evidence case where the correct action is to ask. Branches have isolated snapshots; only the selected trajectory can commit. Terminal-state checking and repeated-trial reliability have a precedent in [τ-bench](https://arxiv.org/abs/2406.12045).

1. **Compare two inner-loop policies.** Give both the same proposer, tools, initial state, and task instances. The guided policy explores continuations and uses a judge to choose which to pursue and return. The baseline spends the same allowance on independent direct attempts and selects from the completed attempts using the same terminal judge. Also retain the direct single-trajectory policy as a reference. With the proposer and terminal judge held fixed, the matched comparison tests whether adaptive branching helps more than spending on more independent attempts. Charge proposal, judge, and tool calls to each policy. Keep the independent checker hidden from both.
2. **Measure progress at common spend checkpoints.** Let each session stop naturally within a declared budget cap. At each checkpoint, record the result the policy could actually return using only information available by then. Carry a finished session’s answer forward and retain its actual cost. Verify these snapshots offline. A correct discarded branch counts as evidence about the proposer, while only the returned result counts as a delivery success. Search strategy and allocation of test-time compute can affect outcomes even with the same underlying model. [Snell et al.](https://arxiv.org/abs/2408.03314)
