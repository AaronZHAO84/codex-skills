---
name: task-orch
description: Use when starting any simple or complex task that needs structured orchestration, traceable progress, HTML and Markdown records, explicit completion evidence, or optional scope selection.
---

# TaskOrch（Task Orchestration）

TaskOrch 是任务入口与协调层。Superpowers 是主要执行核心；Murpick 是可选的范围 intake 和候选选择工具。TaskOrch 只负责协调、呈现、记录和交付。

## 标准流程

1. 识别目标、约束、输出路径，分类 simple、medium、complex。
2. 选择最小充分流程：simple 任务用单一 skill，多步骤任务用 Superpowers 工作流。
3. 只有在改善边界、候选项或确认时才使用 Murpick。
4. 把 Murpick 的选择和未选择项记录为范围决策，不以它替代 spec 或 plan。
5. 调用对应 Superpowers skill，保留 spec、plan、实现、测试、调试、review 和 verification，不重复后续阶段。
6. 仅在真实决策点提供简洁 HTML 确认，不暂停已批准计划覆盖的低风险步骤。
7. Markdown 记录输入、决策、skills、阶段、输出、证据、阻塞和确认；HTML 提供用户检查视图。
8. 按复杂度创建最小目录：simple 默认 `spec`、`plan`、`execution`、`verification`；其他目录按需增加。
9. 状态使用 not started、in progress、awaiting confirmation、complete、partial、skipped、blocked；必须有验证证据才能 complete。

## Prompt contract

```text
Use TaskOrch for this task. First classify its complexity and choose the smallest sufficient workflow. Use Superpowers as the main execution process. Use Murpick only if it improves scope or option selection. Preserve Superpowers' spec and plan; do not duplicate its later phases. Report selected Skills, current stage, decisions, evidence, blockers, and completion status. Show user-facing reports as HTML and keep Markdown records.
```

严格透明模式下，执行前和每次真实阶段转换报告精确 skill 名称与 namespace。用户取消的 skill 保持 disabled，除非用户明确重新启用。

## 边界

- Murpick 选择和澄清；Superpowers 规划和执行；TaskOrch 协调和呈现。
- Superpowers-led 工作必须有 spec 与 plan，小任务可简洁。
- trivial 任务不创建完整 Murpick menu；只有真正独立的任务才并行。
- 不重复已完成的 brainstorming、planning、testing、debugging、review 或 verification。

## WorkBuddy adaptation

将本目录放入 WorkBuddy 支持的 skills 目录，确保 `SKILL.md` 位于 skill 根目录。若 WorkBuddy 没有 Superpowers 或 Murpick，同名能力不可用时保留 TaskOrch 的流程规则，并在记录中标注缺失 skill、替代路径和影响；不得假装已调用。
