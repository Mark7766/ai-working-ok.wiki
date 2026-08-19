# 🔄 PDCA 工作流

PDCA（Plan → Do → Check → Act）是 ai-working-ok 的方法论引擎。每一项工作任务都按这四个阶段闭环执行，**Act 阶段不可跳过**。

```
知识工作者发起任务
      │
      ▼
AI Agent 被激活
      │
      ├── Plan:   读取记忆文件，理解上下文
      ├── Do:     执行工作任务
      ├── Check:  验证输出质量（对照 work-standards.md）
      └── Act:    更新记忆文件，沉淀经验（⚠️ 不可跳过）
```

---

## 1. Plan — 理解与规划（任务开始前）

在开始任何工作之前，AI 必须加载项目上下文：

1. 阅读 `AGENTS.md` — 项目工作方法论
2. 阅读 `.github/agent/memory/project-memory.md` — 项目背景和约束
3. 阅读 `.github/agent/memory/decisions-log.md` — 历史决策
4. 阅读 `.github/agent/memory/task-history.md` — 近期任务
5. 如果任务不明确，列出假设并向用户确认
6. 输出工作计划：目标、方法、步骤、预期产出、风险

> 💡 这一步约 30 秒，但保证了 AI "带着记忆工作"。

## 2. Do — 执行任务

按计划执行工作任务。ai-working-ok 预定义了 [[工作场景]] 中的 7 种标准流程，AI 会按对应场景的 Step-by-Step 执行：

- 调研类：多源收集信息、标注来源、交叉验证
- 撰写类：遵循文档结构规范，先大纲后正文
- 方案类：SMART 目标、多方案对比、风险识别
- 分析类：先有数据后有结论，结论可追溯

## 3. Check — 验证质量（对照 work-standards.md）

完成任务后，AI 对照工作规范自检：

- ✅ 逻辑是否闭环？前后是否矛盾？
- ✅ 数据是否准确？来源是否可靠？（信息来源分 A/B/C/D 四级）
- ✅ 格式是否规范？（文档结构、编号、命名）
- ✅ 是否满足了用户的核心诉求？

输出质量不达标时，返回 Do 阶段修正。

## 4. Act — 沉淀反馈（⚠️ 不可跳过）

**本阶段是每次任务的最后一步，必须在返回最终结果之前完成。** 即使任务简单，也必须在输出中写明「记忆更新」小节（哪怕是"无需更新"）。

1. 更新 `task-history.md` — 记录本次任务摘要（**始终执行**）
2. 如有方法论 / 方案决策变化 → 更新 `decisions-log.md`（新增 WDR）
3. 如有项目基本事实变化 → 更新 `project-memory.md`
4. 在响应末尾输出「## 记忆更新」小节，列出哪些记忆文件被更新

### 可以跳过 Act 的唯一合法条件

- **纯问答**：用户只是问"这个概念是什么意思"
- **零产出的讨论**：没有任何文件变更或决策产生

即使跳过，也建议写明原因（如"跳过（原因：纯问答）"）——表明你意识到了 Act 阶段的存在。

---

## 5. 常见问题

**Q: AI 每次都真的会读记忆文件吗？**
`AGENTS.md` 顶部的 PDCA 强制指令是 AI 对话的第一道指令。Codex Desktop 会自动加载 `AGENTS.md`；即使 AI 忘记，`⛔ 以上步骤不可跳过` 也会提醒它。

**Q: 任务太简单，也要执行 Act 吗？**
纯问答、概念解释等零产出任务可以跳过 Act，但要写明跳过原因。只要产生了文件变更或决策，就必须执行。

**Q: 如何和 Superpowers 等工具组合？**
Superpowers 管"怎么做"（brainstorming / writing-plans / executing-plans），ai-working-ok 管"别忘了什么"（记忆 + PDCA）。两者互补，组合使用见仓库中的 [`docs/superpowers-combo.md`](https://github.com/Mark7766/ai-working-ok/blob/main/docs/superpowers-combo.md)。

---

> 想了解每种工作场景的详细 Step-by-Step？请看 [[工作场景]]。
