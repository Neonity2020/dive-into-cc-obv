---
title: Extensibility
status: seed
source: ../_sources/build-your-own-agent.md
tags: [agents, tools, plugins, extensibility]
lang: zh-CN
translation_of: ../../agents/extensibility.md
---

# Extensibility

English version: [Extensibility](../../agents/extensibility.md)

## Question

Tools、custom instructions、hooks、skills、plugins 和 external servers 如何进入 agent，同时不吃光 context 或 authority？

## Core Model

每个 extension 都触碰 loop 里的一个或多个点：

```txt
assemble context -> call model -> execute action
```

Extensions 可以改变：

- model 看到什么
- model 能调用什么 tools
- execution 前后发生什么

## Context-Cost Ladder

| Mechanism | Context Cost | Use For |
|:--|:--|:--|
| Hooks | Zero or near-zero | 不需要 model attention 的 lifecycle automation。 |
| Skills | Low | 条件触发的 procedural guidance。 |
| Plugins | Medium | 打包 capabilities、tools 和 instructions。 |
| MCP/tools | High | model 必须理解的新 callable surfaces。 |

## Toy Version

```txt
extensions = discover_extensions(task)
instructions += load_relevant_skills(extensions)
tools += load_relevant_tool_schemas(extensions)
result = run_agent(instructions, tools)
```

toy 版本已经危险了：`load relevant` 会成为真正的难题。

## Production Pressure

如果每个 extension 都 eager inject instructions 和 schemas，agent 会死于 context bloat。Extensibility 必须 lazy、scoped，并且 permission-aware。

## Design Choices

- 只在 task match 时加载 instructions。
- 只在 model 需要那类 tool 时暴露 tool schemas。
- 尽可能让 hooks 在 model context 之外运行。
- 把 third-party extension code 当作 supply-chain 和 permission problem。

## Failure Modes

- Tool overload 让 model 更难选择 actions。
- Extension instructions 和 core policy 冲突。
- Plugin 在没有明确 user consent 的情况下扩大 execution authority。
- High-context tools 挤掉 repository 或 task context。

## Links

- [Context Management](context-management.md)
- [Safety Posture](safety-posture.md)

