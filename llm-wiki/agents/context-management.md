---
title: Context Management
status: seed
source: ../_sources/build-your-own-agent.md
tags: [agents, context, memory]
---

# Context Management

中文版本: [Context Management](../zh/agents/context-management.md)

## Question

The context window is finite. What should the model see now?

## Core Model

Context is the working memory of the agent. It is not storage. Storage can be large; context must be curated.

```txt
repository/files/logs/history -> selection/compression -> model context
```

The central skill is deciding what stays lossless, what gets summarized, and what can be retrieved later.

## Options

| Approach | Good At | Bad At |
|:--|:--|:--|
| Simple truncation | Easy to implement. | Loses early constraints and decisions. |
| Sliding window | Predictable. | Has no semantic sense of importance. |
| Single summarization | Compact. | One bad summary can erase critical details. |
| RAG | Can reach large corpora. | Retrieval quality becomes the bottleneck. |
| Graduated compaction | Preserves more signal longer. | More moving parts. |

## Graduated Compaction

Use the least destructive compression first:

```txt
budget trimming -> history trimming -> cache-aware compression -> virtual projection -> full summary
```

The exact stages can vary. The principle is stable: do cheap, local reductions before expensive semantic rewriting.

## Toy Version

```txt
messages = load_session()
if token_count(messages) > budget:
  messages = keep_system_and_recent(messages)
  messages.insert(1, summarize(older_messages))
```

This is better than truncation, but still fragile because a single summary becomes a trust bottleneck.

## Production Pressure

Context strategy shapes everything else:

- tool results need budgets
- subagents should return summaries
- extension schemas should load lazily
- long sessions need compaction checkpoints
- instructions should be separated from working history

## Failure Modes

- The model forgets the original task.
- A summary drops a constraint that later becomes important.
- Retrieved chunks lack surrounding context.
- Tool schemas crowd out actual task information.

## Links

- [Subagents](subagents.md)
- [Extensibility](extensibility.md)
