---
title: Karpathy Mode Style Guide
status: seed
tags: [style, explanation, first-principles]
---

# Karpathy Mode Style Guide

中文版本: [Karpathy Mode 写作指南](../zh/_meta/karpathy-mode.md)

This wiki uses "Karpathy Mode" as a shorthand for first-principles technical explanation, not as imitation of a living person's exact style.

## Defaults

- Start from the toy system.
- Name the real bottleneck.
- Prefer concrete mechanisms over taxonomy.
- Use short sections with one job each.
- Explain why a production system diverges from the toy system.
- Treat failure modes as part of the concept, not an appendix.

## Page Shape

```md
# Concept

## Question

What problem does this concept solve?

## Core Model

The smallest useful mental model.

## Toy Version

The naive implementation that gets the idea across.

## Production Pressure

What breaks at scale, with users, or under adversarial input?

## Design Choices

The main branches in the design space.

## Failure Modes

How the system fails when the design is wrong.
```

## Writing Rules

- Keep one page centered on one question.
- Use bullets when comparing choices.
- Use tables when the reader needs contrast.
- Avoid vague claims like "more robust" without naming the mechanism.
- Prefer "what state exists, who can mutate it, and when is it trusted?"
