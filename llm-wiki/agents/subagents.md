---
title: Subagents
status: seed
source: ../_sources/build-your-own-agent.md
tags: [agents, subagents, parallelism, context]
---

# Subagents

中文版本: [Subagents](../zh/agents/subagents.md)

## Question

When should an agent split work into isolated subtasks, and what should return to the parent context?

## Core Model

Subagents trade context isolation for coordination cost.

```txt
parent task -> subagent context -> subagent work -> summary returns to parent
```

The parent should receive the result, not the full transcript, unless fine-grained evidence is required.

## Options

| Approach | Good At | Bad At |
|:--|:--|:--|
| Isolated context with summary return | Controls context growth. | Loses fine-grained state unless explicitly returned. |
| Shared context | Maximum information sharing. | Context multiplies quickly. |
| Message passing | Clean boundaries. | Requires protocol design. |

## Toy Version

```txt
for question in research_questions:
  summary = run_subagent(question, isolated_context=True)
  parent_context.append(summary)
```

This works when subtasks are mostly independent and the parent only needs distilled answers.

## Production Pressure

Subagents can make the system look smarter while silently increasing token cost, latency, and coordination complexity.

Useful subagent tasks:

- independent code search
- test failure investigation
- design option comparison
- source summarization

Poor subagent tasks:

- tightly coupled edits to the same files
- decisions requiring shared live state
- permission-sensitive actions without a clear authority model

## Failure Modes

- Summaries omit evidence the parent needs.
- Multiple agents duplicate work.
- Subagents inherit permissions too broadly.
- The parent treats uncertain subagent output as verified fact.

## Links

- [Context Management](context-management.md)
- [Session Persistence](session-persistence.md)
