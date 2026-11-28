# Concepts

## Activation

An activation starts when a message, schedule, external event, or handoff gives an agent work. It can span multiple model and tool calls or survive a process restart. The harness selects the current task, permissions, tools, and state; record decisions and unfinished work for the next activation.

## History, context, and retrieval

- **Durable history:** original events and their provenance, subject to retention and deletion.
- **Active context:** the bounded projection of instructions, tools, summaries, and events visible to one model call.
- **Archival retrieval:** locating and reopening evidence outside that projection. A pointer is not evidence, and availability does not mean the agent will look.

## Inference and the context budget

Distinguish the model limit, the harness working budget, and the compaction trigger. Count rendered input, including instructions, tool definitions and results, and cached tokens. Reserve capacity for generation, reasoning where counted, and tool-return growth. An early background trigger can hide latency; a hard limit needs a fallback.

## Compaction

Compaction replaces part of the working context with a smaller representation. Specify:

1. **Trigger:** when to cut and what happens on overshoot.
2. **Boundary:** what to replace; how much recent history to keep verbatim. Preserve tool exchanges and keep enforced permissions outside summaries.
3. **Representation:** a rolling brief, segmented summaries, or an opaque provider continuation. Carry forward corrections, constraints, and open work.
4. **Resume:** how to reconstruct the next request, validate the checkpoint, and locate original evidence.

Earlier cuts can save input tokens but add calls or cache misses. A longer verbatim tail keeps detail but reduces headroom.

## Effective context is measured

Advertised context is what fits. Effective context is how much history the system can still use without an unacceptable drop in task success or instruction-following. A result is specific to the tested workload, model, and policy. See the [compaction study](studies/01a-effective-context/README.md) and [Pi Durable explainer](explainers/pi-durable-sessions.md).
