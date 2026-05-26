---
title: Contribution Guide
status: seed
tags: [process, maintenance]
---

# Contribution Guide

中文版本: [贡献指南](../zh/_meta/contribution-guide.md)

## Add A Page

1. Pick the smallest question the page can answer.
2. Copy the closest template from `llm-wiki/_templates`.
3. Add frontmatter with `title`, `status`, and `tags`.
4. Link the new page from `llm-wiki/README.md`.
5. If the page is important for LLM navigation, add it to `llm-wiki/llms.txt`.

## Status Values

- `seed`: initial note, useful but not complete.
- `draft`: actively being shaped.
- `stable`: reviewed and internally linked.
- `needs-source`: useful claim, but source needs to be attached.

## Source Notes

When a page comes from a source document, record:

- source title
- local path or URL
- date imported
- what was extracted
- open questions

Keep source records separate from distilled concept pages. The source is evidence; the concept page is the model.
