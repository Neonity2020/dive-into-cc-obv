---
title: Safety Posture
status: seed
source: ../_sources/build-your-own-agent.md
tags: [agents, safety, permissions]
lang: zh-CN
translation_of: ../../agents/safety-posture.md
---

# Safety Posture

English version: [Safety Posture](../../agents/safety-posture.md)

## Question

如何让 agent 有用地行动，同时不让它造成不可接受的伤害？

## Core Model

Safety 不是单个 permission prompt。它是围绕 side effects 的 boundary system：

```txt
classify action -> check policy -> maybe ask user -> execute in boundary -> log result
```

好的 safety design 会减少人类必须做出的决策数量，同时让剩下的决策变得有意义。

## Options

| Approach | Good At | Bad At |
|:--|:--|:--|
| Layered deny-first policy | 细粒度控制。 | 可能产生 approval fatigue。 |
| Container isolation | 强 filesystem 和 network boundary。 | sandbox 内的 authority 粒度粗。 |
| VCS rollback | file edits 的简单恢复机制。 | 无法防止 shell、network 或 data exfiltration effects。 |
| Approval-only | 容易实现。 | 用户会停止阅读重复 prompts。 |

## Design Rule

Independent layers 应该 independent fail。如果每一层都依赖同一个 classifier、prompt、token budget 或用户注意力，这个系统看起来分层，实际上没有那么分层。

## Toy Version

```txt
if action.type == "read":
  allow()
elif action.type == "write_workspace":
  allow_if_path_in_workspace()
elif action.type == "network" or action.type == "shell":
  ask_user()
else:
  deny()
```

这很粗糙，但抓住了本质：在执行前 classify side effects。

## Production Pressure

Approval fatigue 是 safety bug。一个 reflexively 点击 “approve” 的用户，不再是 control system 的一部分。

更好的设计会创造 trusted zones：

- read-only operations
- workspace-only writes
- sandboxed command execution
- persisted allowlists with narrow scope
- high-risk actions 才用 high-friction prompts

## Failure Modes

- Permission prompts 太频繁，用户不再检查。
- Classifier 漏掉 dangerous compound command。
- Rollback 保护了文件，但保护不了 external effects。
- Permissions 静默跨 sessions 持久化。

## Links

- [Session Persistence](session-persistence.md)
- [Extensibility](extensibility.md)

