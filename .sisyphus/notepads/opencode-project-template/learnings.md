# Learnings (opencode-project-template)

Date: 2026-02-17

- Must-Have checks were straightforward to verify via file existence + targeted content markers (PRD, agent-update instructions, setup workflow).
- The strictest stack-agnostic requirement is easiest to violate in "Quick Commands" sections; prefer bracketed placeholders (or clearly labeled examples) for build/test/lint commands.

- If you want `docs/reviews/` as a standard output location for review artifacts, include it explicitly in the scaffold task (and the README structure) to avoid later scope-fidelity failures.

- Keep RCA report paths consistent across workflows: write + read from `docs/reviews/rca-{issue-id}.md`.
