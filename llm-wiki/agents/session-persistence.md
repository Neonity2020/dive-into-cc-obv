---
title: Session Persistence
status: seed
source: ../_sources/build-your-own-agent.md
tags: [agents, persistence, auditability, sessions]
---

# Session Persistence

中文版本: [Session Persistence](../zh/agents/session-persistence.md)

## Question

What should survive when an agent session ends?

## Core Model

Session persistence has two jobs:

- reconstruct what happened
- resume useful work without silently restoring unsafe trust

The important split:

```txt
work history can persist
permission state should be re-established
```

## Options

| Approach | Good At | Bad At |
|:--|:--|:--|
| Append-only JSONL | Auditable, simple, replayable. | Weak query power. |
| Database | Fast queries and rich state. | More infrastructure and less transparent replay. |
| Stateless | Simple. | No resume, fork, or audit trail. |

## Toy Version

```json
{"type":"user_message","text":"fix test"}
{"type":"tool_call","tool":"read_file","path":"src/app.ts"}
{"type":"tool_result","ok":true}
{"type":"assistant_summary","text":"Found failing parser branch."}
```

Append-only logs are boring in the best way: they preserve history without needing a complex state model.

## Production Pressure

Resume is not just loading messages back into context. A real resume needs:

- session log
- compacted summary
- current filesystem state
- current branch and diff
- fresh permission boundary
- clear indication of what is inferred versus observed

## Failure Modes

- Old permissions are restored automatically.
- The log is mutable and loses audit value.
- Resume summary disagrees with actual files.
- A database state becomes canonical while the event trail is incomplete.

## Links

- [Safety Posture](safety-posture.md)
- [Meta Patterns](meta-patterns.md)
