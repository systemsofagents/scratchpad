# 03B: Hill climbing across tasks

**Status:** Proposed. Keep an independent locked evaluation panel.

[Research track](../../notes/03-search-and-hill-climbing.md)

Compare hill climbing and random configuration search on one component (for example, the stopping rule). Match starting configuration, search space, development tasks, and evaluation spend. [GEPA](https://arxiv.org/abs/2507.19457) is a precedent for reflective search. Freeze each policy’s incumbent at predeclared spend checkpoints. Evaluate the frozen configurations on a locked task panel at the same per-session allowance. Repeat the entire outer search with fresh seeds. Release held-out results only after the trajectories are frozen. Repeatedly using the same panel to make design choices turns it into development data; use a fresh confirmation panel if that happens. [Dwork et al.](https://arxiv.org/abs/1506.02629)
