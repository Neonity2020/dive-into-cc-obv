---
title: Karpathy Mode 写作指南
status: seed
tags: [style, explanation, first-principles]
lang: zh-CN
translation_of: ../../_meta/karpathy-mode.md
---

# Karpathy Mode 写作指南

English version: [Karpathy Mode Style Guide](../../_meta/karpathy-mode.md)

这个 wiki 用 "Karpathy Mode" 作为第一性原理技术解释的简称，不是模仿某个现实人物的精确文风。

## 默认姿势

- 从玩具系统开始。
- 说出真正的瓶颈。
- 偏好具体机制，而不是分类学。
- 用短 section，每段只做一件事。
- 解释为什么生产系统会偏离玩具系统。
- 把 failure mode 当作概念的一部分，而不是附录。

## 页面形状

```md
# Concept

## Question

这个概念解决什么问题？

## Core Model

最小可用心智模型。

## Toy Version

能把想法讲清楚的朴素实现。

## Production Pressure

在规模、用户或对抗性输入下会坏在哪里？

## Design Choices

设计空间里的主要分支。

## Failure Modes

设计错了会怎样失败？
```

## 写作规则

- 一页只围绕一个问题。
- 比较选择时用 bullets。
- 读者需要对照时用表格。
- 避免只说“更稳健”这类空话，要说出机制。
- 优先问：“有哪些状态？谁能修改？什么时候可信？”

