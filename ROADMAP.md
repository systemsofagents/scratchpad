# Research and writing plan

The goal for the rest of 2026 and through 2027 is a practitioner’s account of how to assemble reliable human–agent systems. This is a working sequence, not a release schedule or a finished table of contents.

| Part | Question | Next evidence |
| --- | --- | --- |
| **1. State that survives** | What must outlive a model call, a turn, or a restart? | Establish the [compaction](studies/01a-effective-context/README.md) baseline; isolate [archive recall](studies/01b-archive-recall/README.md), then study [workspace continuity](studies/02a-shared-filesystem/README.md). |
| **2. Work across people and agents** | Who sees a change, who owns the next step, and what can they do? | Start with deterministic [shared-session faults](studies/04a-shared-session/README.md); then measure [interaction latency](patterns/interaction-agent.md), then the value of the [Feed](patterns/feed.md), durable commitments, and scoped supervision. |
| **3. Search that accumulates evidence** | When does parallel exploration produce more verified progress than another direct attempt? | Run [guided search](studies/03a-guided-search/README.md) at matched spend before [tuning across tasks](studies/03b-system-hill-climbing/README.md). Transfer to checkable proof tasks only after the baseline works. |

**A recurring example:** A team drafts a release brief. A human changes the audience after the earlier instruction was compacted; two workers continue in parallel; the publishing service later loses a receipt. Each part should introduce one mechanism the prior system needed: retrieving the exact correction, steering or fencing old attempts, checking current authority, and verifying the final effect. A small proof-search example can show which of the same boundaries transfer to research swarms.

Keep the mechanism in the pattern catalog, the experiment in its study, and provider-specific detail in a spec or tutorial. A chapter can explain an untested design, but should say so and show what evidence would change it. Add a separate manuscript only when there is material worth synthesizing.
