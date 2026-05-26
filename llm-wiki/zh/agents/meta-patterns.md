---
title: Agent Meta Patterns
status: seed
source: ../_sources/build-your-own-agent.md
tags: [agents, patterns, architecture]
lang: zh-CN
translation_of: ../../agents/meta-patterns.md
---

# Agent Meta Patterns

English version: [Agent Meta Patterns](../../agents/meta-patterns.md)

## Question

生产级 coding agent design 中反复出现哪些 patterns？

## Pattern 1: Graduated Layers

偏好 staged mechanisms，而不是一个巨大的 mechanism。

Examples：

- safety: classify、sandbox、ask、log、recover
- context: trim、compress、summarize、retrieve
- extensibility: hooks、skills、plugins、tools

重点不是复杂性。重点是 graceful degradation。

## Pattern 2: Append-Only Auditability

系统行动时，把发生了什么写下来。

```txt
event log > hidden mutable state
```

Append-only systems 更容易 replay、inspect、diff 和 trust。Query power 可以之后再加；丢失的 history 加不回来。

## Pattern 3: Model Judgment Inside Deterministic Boundaries

让 model 决定语义上的 next steps。让 harness 强制执行：

- 文件可以写到哪里
- commands 是否可以运行
- context 如何 assemble
- 哪些 tools 可用
- events 如何记录
- 哪些 trust 跨 sessions 保留

## Pattern 4: Context Is The Real Budget

Tokens 不只是成本。Tokens 是 control surface。每条 instruction、tool schema、source chunk 和 prior message 都在争夺 model 的注意力。

## Failure Modes

- 单个 safety mechanism 被当作 defense-in-depth。
- Summaries 在没有 audit trail 的情况下改变任务。
- Extensions 增加能力，却隐藏 context cost。
- Deterministic code 试图解决更适合留给 model 的 semantic problems。

## Links

- [Build Your Own AI Agent](build-your-own-agent.md)
- [Agent Design Space](decision-space.md)

