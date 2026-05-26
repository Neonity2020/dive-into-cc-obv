---
title: Subagents
status: seed
source: ../_sources/build-your-own-agent.md
tags: [agents, subagents, parallelism, context]
lang: zh-CN
translation_of: ../../agents/subagents.md
---

# Subagents

English version: [Subagents](../../agents/subagents.md)

## Question

Agent 什么时候应该把工作拆成 isolated subtasks？什么应该返回 parent context？

## Core Model

Subagents 用 context isolation 换 coordination cost。

```txt
parent task -> subagent context -> subagent work -> summary returns to parent
```

除非需要 fine-grained evidence，否则 parent 应该收到 result，而不是 full transcript。

## Options

| Approach | Good At | Bad At |
|:--|:--|:--|
| Isolated context with summary return | 控制 context growth。 | 除非显式返回，否则会丢失 fine-grained state。 |
| Shared context | 最大信息共享。 | Context 很快成倍增长。 |
| Message passing | 边界清晰。 | 需要 protocol design。 |

## Toy Version

```txt
for question in research_questions:
  summary = run_subagent(question, isolated_context=True)
  parent_context.append(summary)
```

当 subtasks 基本独立、parent 只需要 distilled answers 时，这很有效。

## Production Pressure

Subagents 可能让系统看起来更聪明，同时静默增加 token cost、latency 和 coordination complexity。

适合 subagent 的任务：

- independent code search
- test failure investigation
- design option comparison
- source summarization

不适合 subagent 的任务：

- 对同一批 files 做 tightly coupled edits
- 需要 shared live state 的 decisions
- 没有清晰 authority model 的 permission-sensitive actions

## Failure Modes

- Summaries 省略了 parent 需要的 evidence。
- 多个 agents 重复工作。
- Subagents 继承 permissions 过宽。
- Parent 把不确定的 subagent output 当作 verified fact。

## Links

- [Context Management](context-management.md)
- [Session Persistence](session-persistence.md)

