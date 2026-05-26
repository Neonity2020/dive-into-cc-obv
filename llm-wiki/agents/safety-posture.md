---
title: Safety Posture
status: seed
source: ../_sources/build-your-own-agent.md
tags: [agents, safety, permissions]
---

# Safety Posture

中文版本: [Safety Posture](../zh/agents/safety-posture.md)

## Question

How do you let an agent act usefully without letting it cause unacceptable harm?

## Core Model

Safety is not a single permission prompt. It is a boundary system around side effects:

```txt
classify action -> check policy -> maybe ask user -> execute in boundary -> log result
```

Good safety design reduces the number of decisions humans must make while making the remaining decisions meaningful.

## Options

| Approach | Good At | Bad At |
|:--|:--|:--|
| Layered deny-first policy | Fine-grained control. | Can create approval fatigue. |
| Container isolation | Strong filesystem and network boundary. | Coarse-grained authority inside the sandbox. |
| VCS rollback | Simple recovery for file edits. | Does not prevent shell, network, or data exfiltration effects. |
| Approval-only | Easy to implement. | Users stop reading repetitive prompts. |

## Design Rule

Independent layers should fail independently. If every layer depends on the same classifier, prompt, token budget, or user attention, the system is less layered than it looks.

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

This is crude, but it captures the essential move: classify side effects before execution.

## Production Pressure

Approval fatigue is a safety bug. A user who clicks "approve" reflexively is no longer part of the control system.

Better designs create trusted zones:

- read-only operations
- workspace-only writes
- sandboxed command execution
- persisted allowlists with narrow scope
- high-friction prompts only for high-risk actions

## Failure Modes

- Permission prompts become too frequent to inspect.
- The classifier misses a dangerous compound command.
- A rollback protects files but not external effects.
- Permissions silently persist across sessions.

## Links

- [Session Persistence](session-persistence.md)
- [Extensibility](extensibility.md)
