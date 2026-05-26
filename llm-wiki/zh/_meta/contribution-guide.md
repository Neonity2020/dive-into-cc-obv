---
title: 贡献指南
status: seed
tags: [process, maintenance]
lang: zh-CN
translation_of: ../../_meta/contribution-guide.md
---

# 贡献指南

English version: [Contribution Guide](../../_meta/contribution-guide.md)

## 新增页面

1. 选择这个页面能回答的最小问题。
2. 从 `llm-wiki/zh/_templates` 复制最接近的模板。
3. 添加 frontmatter，包括 `title`、`status` 和 `tags`。
4. 把新页面链接到 `llm-wiki/zh/README.md`。
5. 如果页面对 LLM 导航很重要，也加入 `llm-wiki/zh/llms.txt`。

## Status 值

- `seed`: 初始笔记，有用但尚不完整。
- `draft`: 正在塑形。
- `stable`: 已审阅并完成内部链接。
- `needs-source`: 有用的 claim，但需要补来源。

## Source Notes

当页面来自某个 source document，记录：

- source title
- local path 或 URL
- imported date
- extracted content
- open questions

把 source record 和蒸馏后的 concept page 分开。source 是证据；concept page 是模型。

