---
name: task-orch
description: Use when starting any simple or complex task that needs structured orchestration, traceable progress, HTML and Markdown records, explicit completion evidence, or optional scope selection.
---

# TaskOrch（Task Orchestration）

TaskOrch 是任务入口与协调层。Superpowers 是主要编排和执行核心；Murpick 是可选的需求边界、候选项和确认辅助。TaskOrch 负责协调、呈现、记录和交付，不替代执行 skill。

## 工作流

1. 识别目标、约束、输出路径，判断 simple、medium 或 complex。
2. 选择最小充分路线：simple 任务直接调用单一 skill；多步骤任务使用 Superpowers 工作流。
3. 只有在改善边界定义、候选选择或确认时才使用 Murpick。
4. Murpick 的选择与未选择项都是范围决策；它不能替代 Superpowers 的 spec 或 plan。
5. 按自然顺序调用 Superpowers，保留 spec、plan、实现、测试、调试、review、verification，不重复造流程。
6. 只在真实决策点给出简洁 HTML 确认；不要暂停低风险例行步骤。
7. 用 Markdown 记录输入、决策、skills、阶段、输出、证据、阻塞和确认；为用户生成 HTML 视图。
8. 按复杂度创建最小目录；simple 可用 `spec`、`plan`、`execution`、`verification`，其余目录按需添加。
9. 状态只用 not started、in progress、awaiting confirmation、complete、partial、skipped、blocked；无验证证据不得声称 complete。

## Prompt contract

```text
Use TaskOrch for this task. First classify its complexity and choose the smallest sufficient workflow. Use Superpowers as the main execution process. Use Murpick only if it improves scope or option selection. Preserve Superpowers' spec and plan; do not duplicate its later phases. Report selected Skills, current stage, decisions, evidence, blockers, and completion status. Show user-facing reports as HTML and keep Markdown records.
```

严格透明模式下，在执行前及每个真实阶段转换时报告精确 skill 名称和 namespace。用户取消的 skill 保持 disabled，除非用户明确重新启用。

## 边界与记录

- Murpick 选择和澄清；Superpowers 规划和执行；TaskOrch 协调和呈现。
- `spec` 与 `plan` 对 Superpowers-led 工作必需，小任务可简洁。
- trivial 任务不创建完整 Murpick menu；只有真正独立的任务才并行。
- 不重复已完成的 brainstorming、planning、testing、debugging、review 或 verification。
- Markdown 是耐久源文件；HTML 用于 intake、确认、进度和交付报告。重大修订保留旧记录。

## Claude Code adaptation

将本目录复制到 `~/.claude/skills/task-orch/` 或项目内 `.claude/skills/task-orch/`。使用 Claude Code 可用的 skill 名称和工具；不要假设 Codex 专属工具存在。
