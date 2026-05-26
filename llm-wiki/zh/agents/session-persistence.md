---
title: Session Persistence
status: seed
source: ../_sources/build-your-own-agent.md
tags: [agents, persistence, auditability, sessions]
lang: zh-CN
translation_of: ../../agents/session-persistence.md
---

# Session Persistence

English version: [Session Persistence](../../agents/session-persistence.md)

## Question

Agent session 结束后，什么应该保留下来？

## Core Model

Session persistence 有两个工作：

- 重建发生过什么
- 恢复有用工作，同时不静默恢复 unsafe trust

重要的分割是：

```txt
work history can persist
permission state should be re-established
```

## Options

| Approach | Good At | Bad At |
|:--|:--|:--|
| Append-only JSONL | 可审计、简单、可 replay。 | query power 弱。 |
| Database | fast queries 和 rich state。 | 更多 infrastructure，replay 透明度更低。 |
| Stateless | 简单。 | 没有 resume、fork 或 audit trail。 |

## Toy Version

```json
{"type":"user_message","text":"fix test"}
{"type":"tool_call","tool":"read_file","path":"src/app.ts"}
{"type":"tool_result","ok":true}
{"type":"assistant_summary","text":"Found failing parser branch."}
```

Append-only logs 是最好的那种无聊：它们保留 history，而不需要复杂 state model。

## Production Pressure

Resume 不只是把 messages 重新塞回 context。真正的 resume 需要：

- session log
- compacted summary
- current filesystem state
- current branch and diff
- fresh permission boundary
- 明确哪些是 inferred，哪些是 observed

## Failure Modes

- Old permissions 被自动恢复。
- Log 可变，失去 audit value。
- Resume summary 和 actual files 不一致。
- Database state 成为 canonical，但 event trail 不完整。

## Links

- [Safety Posture](safety-posture.md)
- [Meta Patterns](meta-patterns.md)

