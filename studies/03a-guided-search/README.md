# 03A: Guided search at equal spend

**Status:** Proposed. Reuses a correction-sensitive environment from 01B.

[Research track](../../notes/03-search-and-hill-climbing.md)

Reuse [01B’s correction fixture](../01b-archive-recall/README.md) in a resettable calendar simulator. Grade the authorized edit, unrelated entries, cited source, and event log using a frozen checker. Include a missing-evidence case where the correct action is to ask. Branches have isolated snapshots; only the selected trajectory can commit. Terminal-state checking and repeated-trial reliability have a precedent in [τ-bench](https://arxiv.org/abs/2406.12045).

1. **Compare two inner-loop policies.** Give both the same proposer, tools, initial state, and task instances. The guided policy explores continuations and uses a judge to choose which to pursue and return. The baseline spends the same allowance on independent direct attempts and selects from the completed attempts using the same terminal judge. Also retain the direct single-trajectory policy as a reference. With the proposer and terminal judge held fixed, the matched comparison tests whether adaptive branching helps more than spending on more independent attempts. Charge proposal, judge, and tool calls to each policy. Keep the independent checker hidden from both.
2. **Measure progress at common spend checkpoints.** Let each session stop naturally within a declared budget cap. At each checkpoint, record the result the policy could actually return using only information available by then. Carry a finished session’s answer forward and retain its actual cost. Verify these snapshots offline. A correct discarded branch counts as evidence about the proposer, while only the returned result counts as a delivery success. Search strategy and allocation of test-time compute can affect outcomes even with the same underlying model. [Snell et al.](https://arxiv.org/abs/2408.03314)

### Transfer test: verified work frontier

After the calendar baseline works, use held-back Lean goals with known solutions. Compare a single agent, fixed parallel attempts, and a shared frontier of candidate claims and dependencies under the same total budget, including verification. For all arms, pin the exact goal, allowed assumptions and checker, and score original goals verified, not subgoals produced. Reject a proof of a weaker statement or one that depends on an unresolved assumption. Keep promising but unverified candidates separate from results others may rely on.

Include three failure cases: a model call never started, a completed attempt exhausted its budget, and a candidate's checker timed out. Record actual costs in each case. Only relevant evidence changes a claim's status; a checker outage leaves the candidate unverified, and a provider outage should not demote the goal. [Unsorry’s run](https://raw.githubusercontent.com/agenticsnz/unsorry/main/docs/metrics/phase3-run-001.md) shows how conflating these cases can starve a queue; it does not establish a speedup from decomposition.
