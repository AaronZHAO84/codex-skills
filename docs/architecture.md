# TaskOrch architecture

## Layers

1. `task-orch/` is the canonical Codex source.
2. `docs/` contains human-readable Markdown and HTML views.
3. `dist/` contains platform-specific share packages for Codex, Claude Code, and WorkBuddy.

## Maintenance rule

Make behavioral changes in the canonical source first. Keep platform adapters limited to discovery and packaging differences. Do not create a second orchestration workflow that duplicates Superpowers planning, implementation, testing, debugging, review, or verification.

## Contract

- Classify task complexity.
- Use the smallest sufficient workflow.
- Use Superpowers as the main execution process.
- Use Murpick only when it materially improves intake or scope selection.
- Preserve Markdown records and provide HTML views when user inspection is needed.
- Report explicit status and evidence; do not claim completion without verification.
