# Issues (opencode-project-template)

Date: 2026-02-17

- Plan compliance audit REJECT: `AGENTS.md` hardcodes Node-specific quick commands (`npm test`, `npm run build`, `npm run lint`) instead of stack-agnostic placeholders.
- `README.md` Quick Start references a "setup script" that does not exist; intended setup entrypoint is `docs/workflows/setup-project.md`.
- Workspace contains `tmp/` clones with embedded `.git/` metadata (including author email in logs). If this directory is part of the template distribution, it should be removed and/or ignored.

- Task 4 mismatch: `.gitignore` ignores all `.vscode/` but the plan requires NOT ignoring `.vscode/settings.json` (needs an unignore rule).
- Task 14 mismatch: `docs/workflows/implement-fix.md` points to `docs/rca/`, but RCA outputs are specified as `docs/reviews/rca-{issue-id}.md`.
- Task 19 mismatch: `docs/auto/project-status.md` includes filled-in items (session log entry, tasks/issues) despite a "do not fill project-specific content" constraint.
- Task 16 risk: `docs/templates/prd-template.md` includes a `src/components/...` example directory structure that implies a frontend framework; consider making this fully stack-agnostic.
- Scope creep: `docs/reviews/` directory exists but was not included in Task 1 scaffold (even though multiple workflows reference it).
- Scope creep / guardrail breach: `tmp/` contains many `.claude` references; plan guardrails require no Claude Code-specific references in the template.
