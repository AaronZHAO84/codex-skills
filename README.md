# codex-skills

Personal skills and cross-platform skill packages.

## TaskOrch

`task-orch/` is the canonical, maintainable TaskOrch source for Codex:

- `task-orch/SKILL.md` — orchestration contract and workflow
- `task-orch/agents/openai.yaml` — Codex-specific metadata
- `docs/` — readable Markdown and HTML descriptions
- `dist/` — platform-specific share packages

TaskOrch coordinates work of any size. Superpowers remains the execution core; Murpick is optional for intake and scope selection. Markdown is the durable source of truth, while HTML is the user-facing view.

## Source of truth

Edit the canonical source under `task-orch/` first. Treat `dist/` as release material and update it only when publishing a platform package.

## Validation

Before committing changes, verify that each package contains `SKILL.md`, `DESCRIPTION.md`, and `DESCRIPTION.html` where applicable, and run `git diff --check`.
