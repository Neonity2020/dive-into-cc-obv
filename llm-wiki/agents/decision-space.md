---
title: Agent Design Space
status: seed
source: ../_sources/build-your-own-agent.md
tags: [agents, architecture, design-space]
---

# Agent Design Space

中文版本: [Agent Design Space](../zh/agents/decision-space.md)

## Question

What are the recurring architectural choices every production coding agent has to make?

## Core Model

An agent architecture is a set of answers to bottlenecks:

```txt
capability bottleneck -> model choice
control bottleneck -> harness design
safety bottleneck -> permission architecture
memory bottleneck -> context strategy
scale bottleneck -> extensibility strategy
parallelism bottleneck -> subagent strategy
continuity bottleneck -> persistence strategy
```

The source document argues that the later bottlenecks dominate once model capability is "good enough."

## Decision Table

| Area | Naive Default | Production Pressure |
|:--|:--|:--|
| Reasoning | Put all flow in code | The model may outperform static control flow. |
| Safety | Ask before dangerous actions | Users approve too much and warnings become noise. |
| Context | Keep appending messages | The context window fills and early constraints vanish. |
| Extensibility | Load every tool schema | Tool definitions consume scarce tokens. |
| Subagents | Share all context | Parallel work multiplies token use. |
| Persistence | Resume everything | Old trust and permissions should not silently carry over. |

## Decision Rule

Start with the simplest harness that can:

- record every event
- gate every side effect
- compress context deliberately
- recover from interruption
- make tool authority explicit

Then add scaffolding only where model judgment repeatedly fails.

## Links

- [Build Your Own AI Agent](build-your-own-agent.md)
- [Meta Patterns](meta-patterns.md)
