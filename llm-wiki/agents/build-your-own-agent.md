---
title: Build Your Own AI Agent
status: seed
source: ../_sources/build-your-own-agent.md
tags: [agents, coding-agents, design-space]
---

# Build Your Own AI Agent

中文版本: [Build Your Own AI Agent](../zh/agents/build-your-own-agent.md)

## Question

If you are building a production coding agent, what design decisions matter more than the model choice?

## Core Model

A coding agent is not just an LLM with tools. It is a loop:

```txt
assemble context -> call model -> choose action -> check permission -> execute tool -> record event -> repeat
```

The LLM supplies judgment. The harness supplies boundaries, memory, recovery, auditability, and tool execution.

## The Six Decisions

| Decision | Core Question |
|:--|:--|
| [Reasoning vs Harness](reasoning-harness.md) | How much control lives in the model versus deterministic code? |
| [Safety Posture](safety-posture.md) | How do you stop harmful actions without exhausting the user? |
| [Context Management](context-management.md) | What enters the context window, what is compressed, and what is forgotten? |
| [Extensibility](extensibility.md) | How do tools, plugins, skills, hooks, and custom instructions enter the loop? |
| [Subagents](subagents.md) | When should work branch into isolated contexts? |
| [Session Persistence](session-persistence.md) | What survives across sessions, and what must be re-established? |

## One-Line Thesis

As frontier models become similarly capable, the differentiator shifts toward the operational harness: context discipline, permissioning, persistence, recovery, and extension design.

## Toy Agent

The smallest useful coding agent can be written as:

```txt
state = []
while not done:
  prompt = system_instructions + summarize(state) + user_task
  action = model(prompt, tools=[read_file, edit_file, run_command])
  if allowed(action):
    result = execute(action)
    state.append({action, result})
  else:
    ask_user(action)
```

This toy works until context grows, tools become dangerous, users resume sessions, or extensions multiply.

## Production Pressure

Production agents are shaped by constraints the toy loop hides:

- Context is finite.
- Tool calls have side effects.
- Permissions decay across time and trust boundaries.
- Users stop reading repetitive warnings.
- Long sessions need replay, compaction, and recovery.
- Extensions compete for context and execution authority.

## Links

- [Agent Design Space](decision-space.md)
- [Meta Patterns](meta-patterns.md)
- [Source Record](../_sources/build-your-own-agent.md)
