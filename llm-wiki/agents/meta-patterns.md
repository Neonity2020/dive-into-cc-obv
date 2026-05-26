---
title: Agent Meta Patterns
status: seed
source: ../_sources/build-your-own-agent.md
tags: [agents, patterns, architecture]
---

# Agent Meta Patterns

中文版本: [Agent Meta Patterns](../zh/agents/meta-patterns.md)

## Question

What patterns recur across production coding agent design?

## Pattern 1: Graduated Layers

Prefer staged mechanisms over one giant mechanism.

Examples:

- safety: classify, sandbox, ask, log, recover
- context: trim, compress, summarize, retrieve
- extensibility: hooks, skills, plugins, tools

The point is not complexity. The point is graceful degradation.

## Pattern 2: Append-Only Auditability

When the system acts, write down what happened.

```txt
event log > hidden mutable state
```

Append-only systems are easier to replay, inspect, diff, and trust. Query power can be added later; missing history cannot.

## Pattern 3: Model Judgment Inside Deterministic Boundaries

Let the model decide semantic next steps. Let the harness enforce:

- where files can be written
- whether commands can run
- what context is assembled
- which tools are available
- how events are logged
- what trust carries across sessions

## Pattern 4: Context Is The Real Budget

Tokens are not just cost. Tokens are control surface. Every instruction, tool schema, source chunk, and prior message competes for the model's attention.

## Failure Modes

- A single safety mechanism is treated as defense-in-depth.
- Summaries mutate the task without an audit trail.
- Extensions add power but hide their context cost.
- Deterministic code tries to solve semantic problems better left to the model.

## Links

- [Build Your Own AI Agent](build-your-own-agent.md)
- [Agent Design Space](decision-space.md)
