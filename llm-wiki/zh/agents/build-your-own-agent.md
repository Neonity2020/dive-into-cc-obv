---
title: Build Your Own AI Agent
status: seed
source: ../_sources/build-your-own-agent.md
tags: [agents, coding-agents, design-space]
lang: zh-CN
translation_of: ../../agents/build-your-own-agent.md
---

# Build Your Own AI Agent

English version: [Build Your Own AI Agent](../../agents/build-your-own-agent.md)

## Question

如果你要构建一个生产级 coding agent，哪些设计决策比 model choice 更重要？

## Core Model

Coding agent 不只是一个带 tools 的 LLM。它是一个 loop：

```txt
assemble context -> call model -> choose action -> check permission -> execute tool -> record event -> repeat
```

LLM 提供 judgment。Harness 提供 boundaries、memory、recovery、auditability 和 tool execution。

## 六个决策

| Decision | Core Question |
|:--|:--|
| [Reasoning vs Harness](reasoning-harness.md) | 多少控制权放在 model，多少放在 deterministic code？ |
| [Safety Posture](safety-posture.md) | 如何阻止 harmful actions，同时不耗尽用户注意力？ |
| [Context Management](context-management.md) | 什么进入 context window，什么被压缩，什么被遗忘？ |
| [Extensibility](extensibility.md) | tools、plugins、skills、hooks 和 custom instructions 如何进入 loop？ |
| [Subagents](subagents.md) | 什么时候应该把工作拆进 isolated contexts？ |
| [Session Persistence](session-persistence.md) | 什么跨 session 保留，什么必须重新建立？ |

## One-Line Thesis

当 frontier models 能力越来越接近时，差异会转向 operational harness：context discipline、permissioning、persistence、recovery 和 extension design。

## Toy Agent

最小可用 coding agent 可以写成：

```txt
state = []
while not done:
  prompt = system_instructions + summarize(state) + user_task
  action = model(prompt, tools=[read_file, edit_file, run_command])
  if allowed(action):
    result = execute(action)
    state.append({action, result})
  else:
    ask_user(action)
```

这个 toy 能跑，直到 context 增长、tools 变危险、用户 resume sessions，或者 extensions 开始倍增。

## Production Pressure

生产级 agents 被 toy loop 隐藏掉的约束塑形：

- Context 是有限的。
- Tool calls 有 side effects。
- Permissions 会跨时间和 trust boundaries 衰减。
- 用户会停止阅读重复 warnings。
- 长会话需要 replay、compaction 和 recovery。
- Extensions 争夺 context 和 execution authority。

## Links

- [Agent Design Space](decision-space.md)
- [Meta Patterns](meta-patterns.md)
- [Source Record](../_sources/build-your-own-agent.md)

