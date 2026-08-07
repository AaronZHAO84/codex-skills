# TaskOrch（Task Orchestration）— Codex

## 用途

当任务需要复杂度判断、结构化编排、可追踪进度、HTML/Markdown 记录、明确完成证据或可选范围选择时使用。

## 核心职责

TaskOrch 是入口和协调层；Superpowers 负责主要执行；Murpick 仅在改善范围或候选选择时使用。它不替代 spec、plan、实现、测试、调试、review 或 verification。

## 必须保留的产物

Markdown 作为事实源，HTML 作为用户检查视图。记录输入、决策、skill、阶段、输出、证据、阻塞和确认。状态为：not started / in progress / awaiting confirmation / complete / partial / skipped / blocked。无验证证据不得标记 complete。

## Codex 安装位置

复制整个目录到工作区的 `.agents/skills/task-orch/`，或复制到 Codex 的 skills 目录，并保留 `SKILL.md` 文件名。

## 提示词契约

见 `SKILL.md` 的 Prompt contract；执行时使用 Superpowers 作为主流程，Murpick 只作可选 intake。
