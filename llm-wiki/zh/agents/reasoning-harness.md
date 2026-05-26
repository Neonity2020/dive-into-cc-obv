---
title: Reasoning vs Harness
status: seed
source: ../_sources/build-your-own-agent.md
tags: [agents, reasoning, harness]
lang: zh-CN
translation_of: ../../agents/reasoning-harness.md
---

# Reasoning vs Harness

English version: [Reasoning vs Harness](../../agents/reasoning-harness.md)

## Question

多少决策应该放在 model 内部，多少应该放在 deterministic harness code 里？

## Core Model

Agent 里有两种 intelligence：

- **Model judgment**: 模糊、语义化、可适应。
- **Harness control**: 确定、可检查、可强制执行。

关键不是 “model or code”。关键是决定哪些失败是可接受的。

## Options

| Approach | Good At | Bad At |
|:--|:--|:--|
| Minimal scaffolding | 让强 model 自由发挥，并随着 model 进步受益。 | 更难预测逐步行为。 |
| Explicit state graphs | Workflow 可 debug、可审计。 | 可能过度约束有能力的 model。 |
| Heavy planning scaffolding | 给长任务更多结构。 | Planner logic 会变成产品表面和维护负担。 |

## Toy Version

Minimal harness：

```txt
model chooses next tool call
harness checks if tool call is allowed
harness executes and records the result
```

State graph harness：

```txt
plan -> inspect -> edit -> test -> summarize
```

前者信任 model 的局部 judgment。后者显式化 workflow transitions。

## Production Pressure

随着 models 改进，hard-coded planning 可能变旧。但在受监管、高风险或重复性 workflow 中，explicit state 仍可能是正确 trade-off。

## Failure Modes

- 太多 model freedom：行为意外、可复现性弱、debug 困难。
- 太多 harness control：flow 脆弱、适应慢、重复 model capability。
- Hidden harness logic：用户以为是 model 决定，但 code 静默约束了 action。

## Links

- [Agent Design Space](decision-space.md)
- [Safety Posture](safety-posture.md)

