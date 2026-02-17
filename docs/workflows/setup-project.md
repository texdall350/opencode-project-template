# Setup Project: Guided Setup Workflow

This is the FIRST workflow to run after cloning the template. It connects the PRD, the agent hub, auto-docs, reference docs, and validation into a single setup path.

## Outcome

When you finish this workflow, you have:

- A PRD at `docs/PRD.md`
- Updated project hub at `AGENTS.md`
- Updated project state at `docs/auto/project-status.md`
- Updated technical map at `docs/auto/architecture.md`
- A changelog habit started in `docs/auto/changelog.md`
- Stack-specific reference docs under `docs/reference/` (see `docs/reference/README.md`)
- Real validation commands filled into `docs/workflows/validate.md`
- A working environment (deps + `.env.example`)
- Confidence that Prime works (`docs/workflows/prime.md`)
- A first feature plan ready (`docs/workflows/plan-feature.md`)

## Setup Steps (do these in order)

## Step 1: Initialize git + initial commit of the template

Goal: capture the template baseline before project-specific edits.

```bash
git init
git add -A
git commit -m "chore: initial commit from template"
```

Notes:

- If you created this repo from a GitHub template, it may already have git history. In that case, ensure you have a clean baseline commit on your default branch before continuing.
- Do not commit secrets (do not commit a real `.env`).

## Step 2: Create the PRD (do not skip)

Goal: define the product and scope before building anything.

Choose ONE path:

- Interview-driven PRD: use `docs/templates/prd-interview.md` and follow it until you can generate a complete PRD.
- Template-driven PRD: copy `docs/templates/prd-template.md` into `docs/PRD.md` and fill every placeholder.

Output:

- `docs/PRD.md` exists and is specific enough to drive milestones and architecture decisions.

## Step 3: Update the agent hub (project details + commands)

Goal: make sure every future agent starts with the right context.

Update `AGENTS.md`:

- Replace placeholders in Project Overview and Tech Stack
- Replace Quick Commands with the real commands for *this* repo (build/test/lint)
- Ensure the Workflow Index entries remain correct (this workflow is `docs/workflows/setup-project.md`)

## Step 4: Update project status (milestones + near-term work)

Goal: make project state auto-loadable and always current.

Update `docs/auto/project-status.md`:

- Current Status: set to Working/In Progress/Blocked
- Completed Milestones: list what is already done
- Next Steps: convert your PRD milestones into 3-7 actionable next steps
- Known Issues: capture any open questions / risks from the PRD

## Step 5: Update architecture decisions (as you learn them)

Goal: write down decisions once so every agent repeats them.

Update `docs/auto/architecture.md`:

- System Overview: one paragraph description
- Directory Structure: update once you create or change major folders
- Key Design Decisions: record decisions with rationale and date
- Dependencies: record major libraries/services once chosen

Also update `docs/auto/changelog.md`:

- Add a new entry describing the initial project setup decisions and which files you updated

## Step 6: Generate reference docs for your chosen tech stack

Goal: capture the highest-signal conventions for your stack in this repo.

Read `docs/reference/README.md`, then add 1-3 stack-specific reference docs under `docs/reference/`.

Guidelines:

- Prefer "how we do it here" over generic tutorials
- Include short do/don't checklists and copy-pastable snippets
- Link to official docs for anything deeper

## Step 7: Configure validation with real commands

Goal: make validation executable and consistent.

Update `docs/workflows/validate.md`:

- Replace each `[COMMAND: Configure during setup ...]` placeholder with the actual commands for this repo
- Ensure the commands match what you listed in `AGENTS.md` Quick Commands (or link to the more complete `docs/workflows/validate.md` list)

Keep it stack-agnostic in intent, but specific in the commands you choose.

## Step 8: Set up environment (.env.example + dependencies)

Goal: anyone can run the project locally without guessing.

Do the following:

- Create `.env.example` (document required environment variables; use safe placeholder values)
- Install dependencies using your stack's package manager (examples: `npm install`, `pip install -r requirements.txt`, `uv sync`, `go mod download`)
- Run any one-time setup your stack needs (migrations, codegen, etc.)

Rules:

- Commit `.env.example`.
- Do NOT commit a real `.env`.

## Step 9: Prime the agent (verify the template loop works)

Goal: prove the loop is runnable before starting real work.

Follow `docs/workflows/prime.md`:

- Confirm core docs are readable (including `AGENTS.md`)
- Identify the real build/test/lint commands from your repo configuration
- Run the core validation commands you configured in `docs/workflows/validate.md` (at minimum: lint + build, plus tests if they exist)

If Prime reveals gaps (missing commands, missing docs, unclear structure), fix them now.

## Step 10: Plan the first feature

Goal: convert the PRD into an execution-ready plan.

Use `docs/workflows/plan-feature.md` to create your first plan in `.sisyphus/plans/`.

Input suggestions:

- Pick a thin vertical slice from `docs/PRD.md` (a single user outcome)
- Ensure the plan includes concrete validation commands from `docs/workflows/validate.md`

## Final Checklist

- [ ] `docs/PRD.md` exists (created from `docs/templates/prd-interview.md` or `docs/templates/prd-template.md`)
- [ ] `AGENTS.md` has real project overview, tech stack, and quick commands
- [ ] `docs/auto/project-status.md` milestones and next steps reflect the PRD
- [ ] `docs/auto/architecture.md` includes at least one recorded decision
- [ ] `docs/auto/changelog.md` has an entry for your setup changes
- [ ] `docs/reference/README.md` was followed; at least one reference doc exists under `docs/reference/`
- [ ] `docs/workflows/validate.md` has real commands (no setup placeholders remain)
- [ ] `.env.example` exists and no secrets are committed
- [ ] Prime ran successfully using `docs/workflows/prime.md`
- [ ] A first feature plan exists under `.sisyphus/plans/` (created via `docs/workflows/plan-feature.md`)

## What's Next (PIV Loop)

From here, run the standard loop:

- Prime: `docs/workflows/prime.md`
- Plan: `docs/workflows/plan-feature.md`
- Execute: `docs/workflows/execute.md`
- Validate: `docs/workflows/validate.md`
- Review and commit:
  - Code review: `docs/workflows/code-review.md`
  - System review: `docs/workflows/system-review.md`
  - Commit: `docs/workflows/commit.md`

When something breaks:

- Root cause: `docs/workflows/bug-fix-rca.md`
- Implement fix: `docs/workflows/implement-fix.md`
