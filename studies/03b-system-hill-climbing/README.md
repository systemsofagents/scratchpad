# 03B: Hill climbing across tasks

**Status:** Proposed. Keep an independent locked evaluation panel.

[Research track](../../notes/03-search-and-hill-climbing.md)

**Compare two outer-loop policies.** Start both from the same agent configuration. Let hill climbing propose changes to one component, such as the stopping rule, and accept candidates on a development panel. Reflective prompt search has a precedent in [GEPA](https://arxiv.org/abs/2507.19457); start with a smaller controlled experiment. Give random configuration search the same configuration space, starting point, development tasks, and total evaluation spend. Freeze each policy’s incumbent at predeclared spend checkpoints. Evaluate the frozen configurations on a locked task panel at the same per-session allowance. Repeat the entire outer search with fresh seeds. Release held-out results only after the trajectories are frozen. Repeatedly using the same panel to make design choices turns it into development data; use a fresh confirmation panel if that happens. [Dwork et al.](https://arxiv.org/abs/1506.02629)
