---
name: task-orch
description: Use when starting any simple or complex task that needs structured orchestration, traceable progress, HTML and Markdown records, explicit completion evidence, or optional scope selection.
---

# TaskOrch（Task Orchestration）

TaskOrch 是任务入口与协调层。Superpowers 是主要的编排和执行核心；Murpick 是可选的需求边界、候选项和确认辅助。TaskOrch 负责协调、呈现、记录和交付，不替代任何执行 skill。

## Workflow

1. 识别目标、约束、输出路径，并判断任务为 simple、medium 或 complex。
2. 选择最小充分路线：simple 任务直接调用单一 skill；多步骤任务采用现有 Superpowers 工作流。
3. 只有在能改善边界定义、候选选择或确认时才提供 Murpick intake；不要为形式而调用 Murpick。
4. 若使用 Murpick，将选择项和未选择项都视为范围决策；Murpick 不能替代 Superpowers 的 spec 或 plan。
5. 按自然顺序调用所需 Superpowers skill，保留 spec、plan、实现、测试、调试、review 和 verification；不要再造第二套计划或验证流程。
6. 只在真实决策点呈现简洁的 HTML 确认内容；已由批准计划覆盖的低风险例行步骤不暂停。
7. Markdown 是持久化事实源，记录输入、决策、skill 名称、阶段、输出、证据、阻塞和确认；用户需检查的内容生成 HTML 视图。
8. 用户指定输出路径时，按复杂度创建最小目录；simple 可使用 `spec`、`plan`、`execution`、`verification`，只有确有需要才增加 `intake`、`decisions`、`artifacts`、`delivery`。
9. 状态只能使用：not started、in progress、awaiting confirmation、complete、partial、skipped、blocked。没有验证证据不得声称 complete。

## Prompt contract

```text
Use TaskOrch for this task. First classify its complexity and choose the smallest sufficient workflow. Use Superpowers as the main execution process. Use Murpick only if it improves scope or option selection. Preserve Superpowers' spec and plan; do not duplicate its later phases. Report selected Skills, current stage, decisions, evidence, blockers, and completion status. Show user-facing reports as HTML and keep Markdown records.
```

严格透明模式下，在执行前及每次真实阶段转换时报告精确 skill 名称和 namespace。用户取消的 skill 保持 disabled，除非用户明确重新启用。

## Boundaries

- Murpick 负责选择和澄清；Superpowers 负责规划和执行。
- TaskOrch 负责协调和呈现，不替代二者。
- Superpowers-led 工作的 `spec` 与 `plan` 是必需产物，小任务可简洁。
- trivial 任务不创建完整 Murpick menu。
- 仅当任务真正独立时才并行。
- 不重复 Superpowers 已完成的 brainstorming、planning、testing、debugging、review 或 verification。

## Records

Markdown 是耐久源文件；HTML 用于用户可见的 intake、确认、进度和交付报告。重大修订保留旧记录，不静默覆盖。

## Codex adaptation

在 Codex 中将本文件放入 `.agents/skills/task-orch/SKILL.md` 或 Codex skills 目录。优先使用已安装的 Superpowers、Murpick 和相关领域 skill；输出文件使用工作区绝对路径并在交付前执行验证。
