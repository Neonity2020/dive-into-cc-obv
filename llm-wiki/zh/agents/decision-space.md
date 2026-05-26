---
title: Agent Design Space
status: seed
source: ../_sources/build-your-own-agent.md
tags: [agents, architecture, design-space]
lang: zh-CN
translation_of: ../../agents/decision-space.md
---

# Agent Design Space

English version: [Agent Design Space](../../agents/decision-space.md)

## Question

每个生产级 coding agent 都必须面对哪些反复出现的架构选择？

## Core Model

Agent architecture 是一组对 bottlenecks 的回答：

```txt
capability bottleneck -> model choice
control bottleneck -> harness design
safety bottleneck -> permission architecture
memory bottleneck -> context strategy
scale bottleneck -> extensibility strategy
parallelism bottleneck -> subagent strategy
continuity bottleneck -> persistence strategy
```

source document 的主张是：当 model capability “足够好”之后，后面的 bottlenecks 会主导系统质量。

## Decision Table

| Area | Naive Default | Production Pressure |
|:--|:--|:--|
| Reasoning | 把所有 flow 放进 code | Model 可能比 static control flow 更会处理语义决策。 |
| Safety | 危险 action 前询问 | 用户会过度 approve，warnings 会变成噪音。 |
| Context | 不断 append messages | context window 填满，早期约束消失。 |
| Extensibility | 加载所有 tool schemas | Tool definitions 消耗稀缺 tokens。 |
| Subagents | 共享所有 context | 并行工作会放大 token use。 |
| Persistence | resume 一切 | 旧 trust 和 permissions 不应静默继承。 |

## Decision Rule

从最简单的 harness 开始，但它必须能：

- 记录每个 event
- gate 每个 side effect
- 有意识地压缩 context
- 从 interruption 中恢复
- 明确 tool authority

然后只在 model judgment 反复失败的地方添加 scaffolding。

## Links

- [Build Your Own AI Agent](build-your-own-agent.md)
- [Meta Patterns](meta-patterns.md)

