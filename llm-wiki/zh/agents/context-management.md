---
title: Context Management
status: seed
source: ../_sources/build-your-own-agent.md
tags: [agents, context, memory]
lang: zh-CN
translation_of: ../../agents/context-management.md
---

# Context Management

English version: [Context Management](../../agents/context-management.md)

## Question

Context window 是有限的。model 现在应该看到什么？

## Core Model

Context 是 agent 的 working memory。它不是 storage。Storage 可以很大；context 必须经过 curated。

```txt
repository/files/logs/history -> selection/compression -> model context
```

核心能力是决定什么保持 lossless，什么被 summarized，什么以后再 retrieve。

## Options

| Approach | Good At | Bad At |
|:--|:--|:--|
| Simple truncation | 容易实现。 | 丢失早期 constraints 和 decisions。 |
| Sliding window | 可预测。 | 对语义重要性没有感觉。 |
| Single summarization | 紧凑。 | 一次坏 summary 就可能抹掉关键细节。 |
| RAG | 能触达大型 corpora。 | Retrieval quality 变成瓶颈。 |
| Graduated compaction | 更久保留更多 signal。 | moving parts 更多。 |

## Graduated Compaction

先用破坏性最小的 compression：

```txt
budget trimming -> history trimming -> cache-aware compression -> virtual projection -> full summary
```

具体 stages 可以不同。原则稳定：先做便宜、局部的 reduction，再做昂贵的 semantic rewriting。

## Toy Version

```txt
messages = load_session()
if token_count(messages) > budget:
  messages = keep_system_and_recent(messages)
  messages.insert(1, summarize(older_messages))
```

这比 truncation 好，但仍然脆弱，因为单个 summary 会变成 trust bottleneck。

## Production Pressure

Context strategy 会塑造其他所有东西：

- tool results 需要 budgets
- subagents 应该返回 summaries
- extension schemas 应该 lazy load
- long sessions 需要 compaction checkpoints
- instructions 应该和 working history 分离

## Failure Modes

- Model 忘记原始任务。
- Summary 丢掉后来变重要的 constraint。
- Retrieved chunks 缺少 surrounding context。
- Tool schemas 挤掉真正的 task information。

## Links

- [Subagents](subagents.md)
- [Extensibility](extensibility.md)

