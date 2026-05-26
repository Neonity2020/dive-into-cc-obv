---
title: Extensibility
status: seed
source: ../_sources/build-your-own-agent.md
tags: [agents, tools, plugins, extensibility]
---

# Extensibility

中文版本: [Extensibility](../zh/agents/extensibility.md)

## Question

How do tools, custom instructions, hooks, skills, plugins, and external servers enter the agent without consuming all context or authority?

## Core Model

Every extension touches one or more points in the loop:

```txt
assemble context -> call model -> execute action
```

Extensions can change:

- what the model sees
- what tools the model can call
- what happens before or after execution

## Context-Cost Ladder

| Mechanism | Context Cost | Use For |
|:--|:--|:--|
| Hooks | Zero or near-zero | Lifecycle automation that does not need model attention. |
| Skills | Low | Conditional procedural guidance. |
| Plugins | Medium | Bundled capabilities, tools, and instructions. |
| MCP/tools | High | New callable surfaces the model must understand. |

## Toy Version

```txt
extensions = discover_extensions(task)
instructions += load_relevant_skills(extensions)
tools += load_relevant_tool_schemas(extensions)
result = run_agent(instructions, tools)
```

The toy version is already dangerous: "load relevant" becomes the hard problem.

## Production Pressure

If every extension eagerly injects instructions and schemas, the agent dies by context bloat. Extensibility must be lazy, scoped, and permission-aware.

## Design Choices

- Load instructions only when the task matches.
- Expose tool schemas only when the model needs that tool family.
- Run hooks outside model context when possible.
- Treat third-party extension code as a supply-chain and permission problem.

## Failure Modes

- Tool overload makes the model worse at choosing actions.
- Extension instructions conflict with core policy.
- A plugin expands execution authority without clear user consent.
- High-context tools crowd out repository or task context.

## Links

- [Context Management](context-management.md)
- [Safety Posture](safety-posture.md)
