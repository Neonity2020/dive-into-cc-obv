---
title: Build Your Own AI Agent 来源记录
status: seed
source_path: /Users/andi/Downloads/build-your-own-agent.md
imported: 2026-05-26
tags: [source, agents, architecture]
lang: zh-CN
translation_of: ../../_sources/build-your-own-agent.md
---

# Build Your Own AI Agent 来源记录

English version: [Build Your Own AI Agent Source Record](../../_sources/build-your-own-agent.md)

## Source

本地文件：`/Users/andi/Downloads/build-your-own-agent.md`

归档快照：[raw/build-your-own-agent.md](raw/build-your-own-agent.md)

source 中的标题：`Build Your Own AI Agent: A Design Space Guide`

## 提取内容

source 把生产级 coding agent 拆成六个反复出现的设计决策：

- reasoning 放在哪里
- safety posture
- context management
- extensibility
- subagent isolation
- session persistence

它还指出三个 meta-pattern：

- 用 graduated layering 代替 monolithic mechanisms
- append-only auditability
- deterministic harness 边界内的 model judgment

## 已创建的 Wiki 页面

- [Build Your Own AI Agent](../agents/build-your-own-agent.md)
- [Agent Design Space](../agents/decision-space.md)
- [Reasoning vs Harness](../agents/reasoning-harness.md)
- [Safety Posture](../agents/safety-posture.md)
- [Context Management](../agents/context-management.md)
- [Extensibility](../agents/extensibility.md)
- [Subagents](../agents/subagents.md)
- [Session Persistence](../agents/session-persistence.md)
- [Meta Patterns](../agents/meta-patterns.md)

## Open Questions

- 哪些 claim 需要根据 primary sources 验证后才能标记为 `stable`？
- 应该先补哪类 toy implementation：shell harness、context compactor，还是 permission gate？
- 这个 wiki 应该继续聚焦 Claude Code-style agents，还是扩展到所有 LLM application architecture？

