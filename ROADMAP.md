# Research and writing plan

The goal for the rest of 2026 and through 2027 is a practitioner’s account of how to assemble reliable human–agent systems. This is a working sequence, not a release schedule or a finished table of contents.

Long-running assistance and expert-steered projects are two settings for the same design questions. Both need durable work, shared state, scoped authority, and a way for people to direct the work or let it continue in the background.

| Part | Question | Next evidence |
| --- | --- | --- |
| **1. State that survives** | What must outlive a model call, a turn, or a restart? | Establish the [compaction](studies/01a-effective-context/README.md) baseline; isolate [archive recall](studies/01b-archive-recall/README.md), then study [workspace continuity](studies/02a-shared-filesystem/README.md). |
| **2. Work across people and agents** | Who sees a change, who owns the next step, and what can they do? | Start with deterministic [shared-session faults](studies/04a-shared-session/README.md); then test [Steering](chapters/interaction-agent.md) under load and during corrections. Compare a concise summary with a visible work graph while holding [representation and orchestration](chapters/representation-and-orchestration.md) fixed. Measure when the [Feed](chapters/feed.md) should wake agents, when the [Outbox](chapters/outbox.md) should reach people, and how [Commitments](chapters/commitments.md) and [Oversight](chapters/supervisor-agent.md) keep work accountable. |
| **3. Search that accumulates evidence** | When does parallel exploration produce more verified progress than another direct attempt? | Start with checkable tasks and grade the original goal, not the number of intermediate results. Test [tuning across tasks](studies/03b-system-hill-climbing/README.md) on a held-out panel. |

**A recurring example:** A team drafts a release brief. A human changes the audience after the earlier instruction was compacted; two workers continue in parallel; the publishing service later loses a receipt. Each part should introduce one mechanism the prior system needed: retrieving the exact correction, steering or fencing old attempts, checking current authority, and verifying the final effect. A proof-search example can show which of the same boundaries transfer to an expert-steered project.

Keep the reusable design in its chapter, the experiment in its study, and provider-specific detail in a spec or tutorial. A chapter can explain an untested design, but should say so and show what evidence would change it. Add a separate manuscript only when there is material worth synthesizing.
