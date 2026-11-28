# 01A: Effective context under repeated compaction

**Status:** Priority reference study. The existing runner has smoke fixtures; the matched long-context comparison has not been run.

[Research track](../../notes/01-uncapped-session.md) · [Uncapped session pattern](../../patterns/uncapped-session.md) · [Benchmark runner](../../benchmarks/README.md)

**Hypothesis:** On some workloads, a 250K working window with repeated compaction can support comparable task quality and instruction-following to a full-history run on the same ~1M-context model.

### Paired comparison

- **Full history:** disable compaction and retain the entire trajectory within the model's usable input budget. Size the workload to fit after reserving space for output/reasoning and tool-return growth.
- **Bounded working context:** use the same model, tools, task stream, environment snapshot, and action limits. Compact at 250K rendered input tokens. Fix the summarizer, cut policy, and budgets for summary and recent verbatim tail. Log actual prompt size and compaction overshoot, not just configured thresholds.
- **Both arms:** archive search and replay off. Use some tasks where progress is recoverable from the workspace and others where critical user corrections and constraints exist only in the transcript. Hold tool access and evaluation conditions fixed. Use matched checkpoints of the task stream for boundary-level comparisons and separate end-to-end rollouts to catch differences in behavior after the cut.

### Preflight before using model credits

Use paired histories with the same event count and governing correction, but add a long inert tool result to one. Confirm the actual rendered-token trigger cuts earlier in the longer history and that the full-history control makes no silent cuts. Fixed event-count cuts are useful to test cycle behavior, but are not a stand-in for the token threshold. Save the exact executable configuration, command, model and scenario versions, and grading rules before the reference run.

### What to measure

Predefine a quality margin for task success and for correct actions on user constraints. Compare paired tasks and repeat enough runs to report uncertainty. Do not treat non-significance as equivalence. Score both endpoints separately. Probe whether the agent follows the latest correction, carries unresolved decisions forward, preserves prohibited actions as constraints, and avoids repeating settled work. Measure at each pre/post-cut checkpoint and after several more turns. Report failures and invalid submissions, not only scores on completed runs.

Track peak actual context, cumulative unique history, cached and uncached input, compaction calls, token cost, and median and tail wall-clock latency. An operational definition of **effective context** is the longest equivalent amount of raw history that stays within the prespecified quality margin on both endpoints.

First run **1M full-history vs. 250K compacted**. Then sweep **125K / 250K / 500K** thresholds on the same workload. Separately predefine **0 / 1 / 2 / 4 / 8** cuts at matched milestones to distinguish cycle count from task length. Record summary and tail sizes, token counters, cut placement, and the actual cycle count. Hold the policy constant for the threshold sweep. Compare structured checkpoints and provider-native compaction only after establishing the rolling-summary baseline.

### Closest prior work

- [Benchmarks Are Surprisingly Compaction-Friendly](https://arxiv.org/html/2610.31778#S4): on two 1M-context models, benchmark task scores were broadly stable across 160K–380K triggers. At 160K, Opus 4.6 averaged 4.9 cuts and GPT-5.4 averaged 15.1. ProgramBench lost about one of three task rules in the first summary on average, with omissions increasing across cuts. Workspace-backed tasks can mask these losses. It lacks the 1M uncompacted control.
- [Microsoft CompactionBench](https://www.preprints.org/manuscript/202611.0780): compares repeated compaction at 50% and 90% of input headroom after reserving output. On GPT-5.6 Sol, early synchronous compaction averaged 3.35 passes; the later setting averaged 1.10. Progressive, asynchronous summaries preserve a cacheable prefix and improved quality and cost on that workload. Append-only summaries still consume window space.
- [Compact-Bench](https://arxiv.org/html/2610.31710): the paired same-environment task continuation is a useful control. It also analyzes up to four real compactions, but only six production sessions had scorable details at the third boundary and one at the fourth. That cannot establish a universal reliability limit.
- [CompAct-Bench](https://arxiv.org/html/2611.25673): tests one cut at a time from a fixed environment snapshot with a matched action limit. Useful failure categories include lost progress, repeated work and mistaking tentative information for settled evidence. It is not a repeated-cycle benchmark.
- [ACON](https://proceedings.mlr.press/v306/kang26b.html) provides an optimized compression baseline for past interactions and incoming tool observations; it is not a direct test of effective context across repeated Pi compactions.

The closest evidence suggests small working windows can preserve some outcomes even when instruction-following deteriorates. None of these studies is the exact same-model, same-workload 1M-versus-250K comparison with archive access disabled. A one-shot compression score or long-context retrieval score does not answer the repeated-cycle question.
