# Research and writing plan

The goal for the rest of 2026 and through 2027 is a practitioner’s account of how to assemble reliable human–agent systems. This is a working sequence, not a release schedule or a finished table of contents.

The two pillars are coequal. **Personal agents** make continuity and steering concrete: users can correct the work, leave, and come back to a verified outcome. **Research swarms** make depth and verification concrete: agents pursue bounded lines of inquiry, retain uncertainties and negative results, and combine only claims that survive independent checks. Both need durable work, shared state, and scoped authority.

| Part | Question | Next evidence |
| --- | --- | --- |
| **1. State that survives** | What must outlive a model call, a turn, or a restart? | Establish the [compaction](studies/01a-effective-context/README.md) baseline; isolate [archive recall](studies/01b-archive-recall/README.md), then study [workspace continuity](studies/02a-shared-filesystem/README.md). |
| **2. Work across people and agents** | Who sees a change, who owns the next step, and what can they do? | Start with deterministic [shared-session faults](studies/04a-shared-session/README.md); then test [Steering](patterns/interaction-agent.md) under load and during corrections. Measure when the [Feed](patterns/feed.md) should wake agents, when the [Outbox](patterns/outbox.md) should reach people, and how [Commitments](patterns/commitments.md) and [Oversight](patterns/supervisor-agent.md) keep work accountable. |
| **3. Search that accumulates evidence** | When does parallel exploration produce more verified progress than another direct attempt? | Start with checkable tasks and grade the original goal, not the number of intermediate results. Test [tuning across tasks](studies/03b-system-hill-climbing/README.md) on a held-out panel. |

**A recurring example:** A team drafts a release brief. A human changes the audience after the earlier instruction was compacted; two workers continue in parallel; the publishing service later loses a receipt. Each part should introduce one mechanism the prior system needed: retrieving the exact correction, steering or fencing old attempts, checking current authority, and verifying the final effect. A small proof-search example can show which of the same boundaries transfer to research swarms.

Keep the mechanism in the pattern catalog, the experiment in its study, and provider-specific detail in a spec or tutorial. A chapter can explain an untested design, but should say so and show what evidence would change it. Add a separate manuscript only when there is material worth synthesizing.
