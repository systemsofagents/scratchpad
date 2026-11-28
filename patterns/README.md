# Patterns

Patterns are reusable ways to assemble agents, tools, and durable state so the system behaves coherently across activations. A pattern describes the roles, the information they exchange, and what can go wrong. It is not a claim that one implementation works for every model or workload.

| Pattern | Use it when |
| --- | --- |
| [The uncapped session](uncapped-session.md) | One tool-using conversation must remain useful after its history no longer fits in a model call. |

**Highest bar for long-term relevance.** A pattern should describe an enduring problem and a reusable arrangement that outlasts a particular model, provider, or prototype. Explain when to use it, where it breaks, and which claims are proposed, observed, or replicated. Link each evidence claim to its [study](../studies/README.md); don't promote a result beyond the conditions it tested.

Use [Concepts](../CONCEPTS.md) for shared terms and the [research tracks](../README.md#research-tracks) for the research agenda. Keep implementation details in specs and prototypes; link them rather than duplicating them here.
