# Research resources

Public sources worth returning to. For each case, separate the artifact, what was checked, and what we can learn about the agent system. These are external references, not results from our studies.

## Research swarms: reconstructing the Riemann proof

**Start here:** [Jiewen Wang, *From Lean to a Natural-Language Proof of the Riemann Hypothesis* (28 Nov 2026), Part I](https://hexagonmath.org/pdf/2611.01238v1) · [Interactive proof map](https://adjoint-functor.github.io/theta-periods-to-rh-reader/).

The team worked backward from classical RH, gave agents subproblems with explicit premises and conclusions, and checked that branches supplied the right inputs where they joined. A separate set of agents reviewed the main argument using the manuscript and cited literature. The paper reports AI review of the prose reconstruction, not end-to-end specialist verification, a new proof of Dirichlet GRH, or an independently established simplification.

### Artifacts and checks

- [Alpöge’s announcement](https://alpo.ge/remark.pdf) and [Andrew Sutherland’s independent checks](https://math.mit.edu/~drew/grh/). The original formal argument covers classical RH and GRH for Dirichlet L-functions.
- [Sernau and collaborators’ Lean rewrite, pinned revision](https://github.com/lsernau/grh-lean/tree/72fead102f66). The compact edition has about 76,000 lines of code excluding blanks and comments. [MIT checks of both editions](https://math.mit.edu/~drew/shortgrh/) and [Waterloo’s compact-edition check](https://mrubinst.github.io/grh-lean-compact-check/) concern the formal artifacts, not Wang’s prose. Shorter code alone does not establish simpler mathematics.
- [Vincent Liu, *The Rhythm of Primes*](https://hexagonmath.org/pdf/2611.01236v1). A separate exposition of the wider Dirichlet GRH argument; Appendix C maps sections to Lean modules and Appendix E records the author’s rebuild of the readable edition.
- [VerifyTask progress](https://riemann.verifytask.cn/). Follow proposed refactorings and their checks. Treat coverage, compression, replay status, and mathematical simplification as separate claims.

### Related design and a study question

- [Danus: Orchestrating Mathematical Reasoning Agents with Fact-Graph Memory](https://arxiv.org/abs/2607.06447v2). A coordinator assigns parallel proof work; a separate verifier gates entry into a shared graph of claims, proofs, and dependencies. The paper reports case studies, not a guarantee that a verifier catches every invalid claim.
- **Question to test:** At the same budget, does a shared dependency graph beat a shared transcript at producing steps that survive independent checks? Count accepted steps that compose into their parent claim, rejected steps, and time spent repairing mismatches at joins. Keep unchecked claims separate from verified ones. See [Facts and Assumptions](../chapters/facts-and-assumptions.md), [Shared Session](../chapters/shared-session.md), and [Oversight](../chapters/supervisor-agent.md).
