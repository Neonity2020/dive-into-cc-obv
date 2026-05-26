[返回中文来源记录](../build-your-own-agent.md)

# Build Your Own AI Agent: 设计空间指南

English version: [raw source snapshot](../../../_sources/raw/build-your-own-agent.md)

> 这不是 coding tutorial。这是一份关于构建生产级 AI agent system 时必须做出的 **design decisions** 指南，来源于对 Claude Code 架构的分析。

每个生产级 coding agent 都必须回答相同的一组反复出现的设计问题。Claude Code 是其中一组答案。本指南描绘这个决策空间，帮助你做出自己的 informed choices。

---

## Decision 1: Reasoning 放在哪里？

**问题：** 你要把多少决策放进 model，多少放进 harness code？

| Approach | Example | Trade-off |
|:---------|:--------|:----------|
| **Minimal scaffolding** | Claude Code（约 1.6% AI logic） | Model 有最大自由度；harness 负责边界。赌的是 model capability 会持续提高。 |
| **Explicit state graphs** | LangGraph | Developer 控制 flow；更容易 debug 和预测。但会约束 model，并且随着 capability 提升需要更新。 |
| **Heavy planning scaffolding** | Devin | Multi-step planners + task trackers。复杂 workflow 更可靠，但 scaffolding 本身会变成维护负担。 |

**来自 Claude Code 的关键洞见：** 当 frontier models 的能力趋同时（SWE-bench 上前三名差距在 1% 以内），**operational harness 会成为 differentiator**，而不是 model 或 scaffolding。投资 deterministic infrastructure（context management、safety、recovery）可能比增加 planning constraints 更能提升可靠性。

**要问自己的问题：**

- 目标 model 有多强？更强的 model 通常需要更少 scaffolding。
- workflow 需要多可预测？受监管领域可能需要 explicit graphs。
- model capability 提升速度有多快？如果 model 很快超过旧约束，heavy scaffolding 会变成 tech debt。

---

## Decision 2: Safety Posture 是什么？

**问题：** 你如何防止 agent 做有害的事情？

| Approach | Example | Trade-off |
|:---------|:--------|:----------|
| **Deny-first with layered enforcement** | Claude Code（7 个 independent layers） | 很安全，但可能产生 approval fatigue（93% 的 prompts 未经仔细审阅就被批准）。需要 graduated trust mechanisms。 |
| **Container isolation** | SWE-Agent、OpenHands（Docker） | 边界强，但粒度粗。container 内部的一切都被允许，外部完全不可达。 |
| **VCS rollback** | Aider（git-based） | 轻量，但只保护 file changes。无法防止 network requests、data exfiltration 或 shell side effects。 |
| **Approval-only** | Basic chatbots | 简单，但规模化后行为上不可靠。用户会停止阅读 prompts。 |

**来自 Claude Code 的关键洞见：** Defense-in-depth 只有在 safety layers 具有 **independent failure modes** 时才有效。Claude Code 的 layers 共享一个经济约束（token costs）：超过 50 个 subcommands 的 commands 会完全绕过 security analysis。设计 layers 时要让它们独立失败。

**关于 approval fatigue 的关键洞见：** 用户会批准 93% 的 permission prompts。解法不是更多 warnings，而是 **重构边界**：用 sandboxing 和 classifiers 创造可自主运行的 safe zones。

**要问自己的问题：**

- agent 最坏能做什么？删除生产数据？发邮件？外泄代码？
- 能否用 sandboxing 减少用户必须做的决策数量？
- safety layers 是否共享 failure modes，例如都依赖 token budget？

---

## Decision 3: 如何管理 Context？

**问题：** context window 是有限的。你如何决定 model 看到什么？

| Approach | Example | Trade-off |
|:---------|:--------|:----------|
| **Graduated compaction pipeline** | Claude Code（5 layers） | 尽可能长时间保留最多信息。实现和 debug 复杂。compression 对用户不可见。 |
| **Simple truncation** | Many basic agents | 容易实现。但会丢失早期关键 context。 |
| **Sliding window** | Some chat applications | 行为可预测。但不知道什么语义上重要。 |
| **RAG (retrieval-augmented)** | Some IDE integrations | 能访问整个 codebase。但 retrieval quality 是瓶颈，取回 chunks 可能缺少 surrounding context。 |
| **Single summarization** | Some agents | 一次 summary pass。但一次 compression 就可能丢掉关键细节。 |

**来自 Claude Code 的关键洞见：** Context 是塑造几乎所有其他架构决策的 **binding constraint**。Lazy loading、deferred tool schemas、summary-only subagent returns、per-tool-result budgets 都是因为 context 稀缺。第一天就要按 context scarcity 来设计。

**Graduated approach：** 先做破坏性最小的 compression。Budget reduction（cheap）→ History trimming（cheap）→ Cache-aware compression（medium）→ Virtual projection（medium）→ Full summarization（expensive, last resort）。

**要问自己的问题：**

- context window size 是多少？它决定 compression 需要多激进。
- 是否需要支持长会话，例如数小时工作？Single-pass truncation 撑不住。
- 能否把 guidance context（instructions）和 working context（conversation）分开？

---

## Decision 4: 如何处理 Extensibility？

**问题：** external tools、custom instructions 和 user customizations 如何接入系统？

| Approach | Example | Trade-off |
|:---------|:--------|:----------|
| **Graduated context-cost mechanisms** | Claude Code（hooks=0, skills=low, plugins=medium, MCP=high） | 不同 extension 对应不同成本。管理复杂，但能扩展。 |
| **Single unified API** | Many tool-use frameworks | 容易理解。但每个 extension 都消耗 context，限制可扩展性。 |
| **Plugin marketplace** | IDE extensions | 生态潜力大。但 quality control 和 security review 会成为瓶颈。 |

**来自 Claude Code 的关键洞见：** 不是所有 extension 都需要消耗 context tokens。Hooks（zero cost）处理 lifecycle events，不接触 context window。Skills（low cost）只在相关时注入。把 high-context-cost mechanisms（MCP）留给真正新的 tool surfaces。

**三个注入点：** 每个 agent loop 都有三个 extension 可以介入的位置：

1. **assemble()** -- model 看到什么（instructions、tool schemas）
2. **model()** -- model 能触达什么（available tools）
3. **execute()** -- action 是否以及如何执行（permission gates、pre/post hooks）

**要问自己的问题：**

- agent 需要支持多少 tools？tools 越多，context pressure 越大。
- 是否需要 third-party extensions？要提前规划 security 和 quality control。
- 能否把 tool schema loading 推迟到 model 真正需要工具时？

---

## Decision 5: Subagents 如何工作？

**问题：** 当 agent spawn subtasks 时，它们共享 context 还是隔离运行？

| Approach | Example | Trade-off |
|:---------|:--------|:----------|
| **Isolated context + summary return** | Claude Code（sidechain transcripts） | 防止 context explosion（约 7x token cost）。但 subagents 不能共享 fine-grained state。 |
| **Shared context** | Some multi-agent frameworks | 信息完全共享。但 N 个 agents 会很快填满 context。 |
| **Message passing** | Actor model systems | 边界清晰。但需要显式 protocol design。 |

**来自 Claude Code 的关键洞见：** Subagent sessions 的 token 成本约为 standard sessions 的 7 倍。只有 summaries 返回 parent；full history 永远不进入 parent context。这对 context conservation 至关重要。

**要问自己的问题：**

- subtasks 是否需要看到彼此的工作？
- 如何防止 N 个 subagents 消耗 N * context_window tokens？
- subagents 继承 parent permissions，还是建立自己的 permissions？

---

## Decision 6: Sessions 如何持久化？

**问题：** session 结束后会发生什么？什么会被带过去？

| Approach | Example | Trade-off |
|:---------|:--------|:----------|
| **Append-only JSONL** | Claude Code | 可审计、可重建、简单。但查询能力弱。 |
| **Database** | Some enterprise agents | rich queries、fast lookups。但增加 infrastructure dependency，降低透明度。 |
| **Stateless** | Most chat APIs | 最简单。但没有 resume、fork 或 audit trail。 |

**来自 Claude Code 的关键洞见：** **resume 时永远不要恢复 permissions。** Trust 必须在当前 session 中重新建立。Security state 不应跨 session boundary 隐式持久化。

**关于 auditability 的关键洞见：** Append-only JSONL 意味着每个 event 都是 human-readable、version-controllable，并且无需 specialized tooling 就能重建。稍微牺牲 query power，换来透明度，是值得的。

---

## Meta-Pattern: 三个反复出现的设计承诺

在全部六个 decisions 中，Claude Code 架构反复出现三个 pattern：

1. **Graduated layering over monolithic mechanisms** -- Safety、context、extensibility 都使用 stacked independent stages，而不是单一方案。

2. **Append-only designs favoring auditability over query power** -- 一切都能被重建；没有东西被 destructive editing。

3. **Model judgment within a deterministic harness** -- Model 自由决策；harness 强制边界。1.6%/98.4% 的比例不是偶然。

---

## Builders 资源

- [shareAI-lab/learn-claude-code](https://github.com/shareAI-lab/learn-claude-code) -- "Bash is all you need." 从零开始一节一节构建 nano Claude Code。
- [ultraworkers/claw-code](https://github.com/ultraworkers/claw-code) -- Rust reimplementation。在保留核心功能的同时，把 512K 行 TypeScript 减到约 20K 行。
- [Yuyz0112/claude-code-reverse](https://github.com/Yuyz0112/claude-code-reverse) -- 可视化 Claude Code 的 LLM interactions。观察不同任务场景下实际发出的 API requests。
- [Haseeb Qureshi's architecture comparison](https://gist.github.com/Haseeb-Qureshi/2213cc0487ea71d62572a645d7582518) -- Claude Code vs Codex vs Cline vs OpenCode 的架构对比。
- [OpenHands](https://github.com/All-Hands-AI/OpenHands) -- Open-source AI coding agent platform（ICLR 2025）。Container-isolation approach。
- [SWE-Agent](https://github.com/SWE-agent/SWE-agent) -- NeurIPS 2024。Docker-based coding agent。
- [Aider](https://github.com/Aider-AI/aider) -- Git-as-safety-net approach to AI coding。

