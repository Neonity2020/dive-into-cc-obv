---
title: LLM Wiki 中文版
status: seed
updated: 2026-05-26
lang: zh-CN
translation_of: ../README.md
---

# LLM Wiki 中文版

English version: [LLM Wiki](../README.md)

一个面向人和 LLM 的知识库，用来拆解、复现和扩展现代 coding agent 的架构。当前 seed 来自 `Build Your Own AI Agent: A Design Space Guide`。

## Karpathy Mode

这里的写法遵循一种“从零搭脑内模型”的风格：

- 先讲系统的最小可运行版本，再讲生产级复杂度。
- 每页只回答一个问题，避免把多个抽象揉在一起。
- 关键概念要能落到 harness、context、tools、permissions、storage 这些可实现部件。
- 偏好 trade-off 和 failure mode，而不是术语堆叠。
- 好的解释应该让读者能自己重新实现一个玩具版。

## 地图

### Seed

- [Build Your Own AI Agent](agents/build-your-own-agent.md)
- [Agent Design Space](agents/decision-space.md)

### Agent Architecture

- [Reasoning vs Harness](agents/reasoning-harness.md)
- [Safety Posture](agents/safety-posture.md)
- [Context Management](agents/context-management.md)
- [Extensibility](agents/extensibility.md)
- [Subagents](agents/subagents.md)
- [Session Persistence](agents/session-persistence.md)
- [Meta Patterns](agents/meta-patterns.md)

### Meta

- [Karpathy Mode Style Guide](_meta/karpathy-mode.md)
- [Contribution Guide](_meta/contribution-guide.md)
- [Seed Source Record](_sources/build-your-own-agent.md)
- [Builder Resources](resources/builder-links.md)

## 如何扩展

新增知识时优先创建小页面，而不是扩大旧页面。一个好页面通常包含：

- **Question**: 这个页面回答什么问题？
- **Core model**: 最小心智模型是什么？
- **Design choices**: 有哪些可选实现？
- **Failure modes**: 会怎么坏？
- **Toy implementation**: 如果要从零写，第一版是什么？

