# Facts and Assumptions

**Status: proposed.** Keep two kinds of information distinct: **facts**, which have evidence sufficient for a stated use, and **assumptions**, which the system is treating as provisionally true. Track [commitments](commitments.md) alongside them. Facts say what we know, assumptions say what we are relying on provisionally, and commitments say what someone has agreed to do.

| Record | What it means | What to preserve |
| --- | --- | --- |
| **Fact** | An existing or newly discovered claim that meets the evidence standard for its use. | The precise claim, its source or check, and when and where it applies. |
| **Assumption** | An unverified premise used to plan, reason, or explore. A hypothesis is an assumption we intend to test. | The premise, why it matters, what depends on it, and what could confirm or disprove it. |

A statement can be a fact about a report without being a fact about the world: “the vendor said the shipment arrived” is not the same as “the shipment arrived.” Repeating a claim across agents or carrying it through a summary does not strengthen its evidence.

## Verify assumptions into facts

When a suitable verifier is available, use it on assumptions that matter to a decision or that other work will build on. A verifier can be an authoritative read-back, a reproducible test, a formal checker, or a person inspecting primary evidence. Choose the claim and acceptance criteria before evaluating the result.

- **Pass:** Promote only the exact claim the check supports. Keep the evidence, verification method, and relevant scope and freshness with the fact.
- **Fail:** Record what the check ruled out. A failed check refutes the assumption only if it actually tested and contradicted that claim.
- **Inconclusive:** Leave the assumption open if the check was unavailable, timed out, or did not cover the claim.

Verified does not mean certain. A verifier can be incomplete, check a proxy, or be gamed. An API accepting a request, for example, does not verify that the intended state changed. Where consequences justify it, prefer a check the proposing agent cannot alter, or confirm through a separate source. If the evidence later goes stale or is overturned, revisit decisions that depended on it.

## Use the distinction at decision time

- **Record what mattered.** For consequential decisions, cite the few facts and assumptions that would change the decision if they were wrong. Keep references through handoffs and compaction rather than letting a summary erase the distinction.
- **Match the evidence to the consequence.** A reversible step can proceed on a stated assumption within its risk and authority limits. Verify a premise that could make an irreversible step wrong, or hold and ask. Evidence about the world does not itself grant permission to act.
- **Revisit decisions when their basis changes.** Preserve earlier records and flag decisions or queued actions for recheck when the underlying evidence expires, conflicts, or is corrected.

## Two uses of the same pattern

- **Personal agent:** “The calendar showed an open slot at 9 a.m.” is a fact about the last check. “That slot is still available” is an assumption until refreshed. The agent can draft an itinerary around it, but checks again before making a booking it is authorized to make.
- **Research swarm:** A proposed lemma is an assumption until a suitable check accepts the exact statement under its declared dependencies. Workers can explore branches that depend on it, but the system cannot count those branches as verified progress. This is the narrower **Verified Work Frontier** application of the pattern.

## First study

Compare free-form shared notes with explicit fact and assumption records on the same multi-agent task. Inject a stale fact, a plausible unsupported premise, a correction during a handoff, a passing check for the wrong claim, and a verifier outage. Check whether the team can keep exploring, avoid acting on a premise that no longer holds, and explain which evidence actually supported its decisions. Measure verified outcomes, rework, and the cost of unnecessary checks.
