---
title: Reasoning vs Harness
status: seed
source: ../_sources/build-your-own-agent.md
tags: [agents, reasoning, harness]
---

# Reasoning vs Harness

中文版本: [Reasoning vs Harness](../zh/agents/reasoning-harness.md)

## Question

How much decision-making should live inside the model, and how much should live in deterministic harness code?

## Core Model

There are two kinds of intelligence in an agent:

- **Model judgment**: fuzzy, semantic, adaptive.
- **Harness control**: deterministic, inspectable, enforceable.

The key move is not "model or code." It is deciding which failures are acceptable.

## Options

| Approach | Good At | Bad At |
|:--|:--|:--|
| Minimal scaffolding | Lets strong models improvise and improve over time. | Harder to predict step-by-step behavior. |
| Explicit state graphs | Debuggable, auditable workflows. | Can overconstrain capable models. |
| Heavy planning scaffolding | More structure for long tasks. | Planner logic becomes product surface and maintenance burden. |

## Toy Version

Minimal harness:

```txt
model chooses next tool call
harness checks if tool call is allowed
harness executes and records the result
```

State graph harness:

```txt
plan -> inspect -> edit -> test -> summarize
```

The first trusts the model's local judgment. The second makes workflow transitions explicit.

## Production Pressure

As models improve, hard-coded planning can become stale. But in regulated, high-risk, or repetitive workflows, explicit state can still be the right trade.

## Failure Modes

- Too much model freedom: surprising behavior, weak reproducibility, hard debugging.
- Too much harness control: brittle flows, slow adaptation, duplicated model capability.
- Hidden harness logic: users think the model decided, but code silently constrained the action.

## Links

- [Agent Design Space](decision-space.md)
- [Safety Posture](safety-posture.md)
