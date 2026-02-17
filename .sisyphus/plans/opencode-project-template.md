# OpenCode Project Template — Build Plan

## TL;DR

> **Quick Summary**: Create a reusable project template that gives OpenCode agents structured context, workflows, and planning infrastructure to systematically build AI/Agent and CLI tool projects. Incorporates Cole Medin's PIV loop (Prime→Implement→Validate) and Avthar's PSB system (Plan→Setup→Build), adapted for OpenCode's native tooling.
> 
> **Deliverables**:
> - AGENTS.md hub file with on-demand workflow linking
> - 10 workflow instruction files in docs/workflows/
> - PRD system (guided interview + manual template)
> - Auto-documentation templates (architecture, changelog, project-status)
> - Reference docs placeholder structure
> - opencode.json configuration
> - Guided setup prompt for new project customization
> - README.md with usage instructions
> 
> **Estimated Effort**: Medium
> **Parallel Execution**: YES — 4 waves
> **Critical Path**: Task 1 (scaffold) → Task 2 (AGENTS.md) → Wave 2 workflows → Wave 3 templates → Task 20 (setup prompt) → Final verification

---

## Context

### Original Request
User wants to build a template so they can systematically create new projects in OpenCode. They referenced two YouTube videos (Cole Medin's agentic engineering tips + Avthar's PSB system) and a GitHub repository (texdall350/aiproject-template, fork of coleam00/habit-tracker) as sources for techniques to template.

### Interview Summary
**Key Discussions**:
- **Project types**: AI/Agent projects and CLI tools (not web apps)
- **Platform**: OpenCode-native only (AGENTS.md + .sisyphus/, NOT .claude/)
- **Workflow files**: Separate .md files in docs/workflows/, linked from AGENTS.md with explicit "read when doing X" instructions (not auto-loaded via glob to minimize context)
- **Plans location**: .sisyphus/plans/ (native to oh-my-opencode, works with /start-work)
- **PRD**: Both a guided interview prompt AND a manual fill-in template
- **Auto-docs**: architecture.md, changelog.md, project-status.md — agent-updated
- **Reference docs**: Empty placeholder structure per project
- **Template usage**: Clone/fork + guided setup prompt

**Research Findings**:
- Cole Medin's 5 meta-skills: PRD-first, modular rules, command-ify, context reset, system evolution
- Avthar's PSB: Plan (15 min), Setup (7-step checklist), Build (plan mode first)
- coleam00/habit-tracker: 10 command files, 5 reference docs, 4 example plans, comprehensive PRD
- Key principle: "Context is King" — keep agent context lightweight, load deeper docs on-demand
- Key anti-patterns: freestyle prompting, bloated context files, not using plan mode

### Metis Review
**Identified Gaps** (addressed):
- AGENTS.md does NOT auto-follow `@file` links — resolved by using "Mechanism B": explicit "When [doing X], read docs/workflows/[file].md" instructions in AGENTS.md
- `opencode.json` was missing from deliverables — added as Task 3 with selective instruction loading (only always-needed files, not all workflows)
- `.sisyphus/` is oh-my-opencode specific, not vanilla OpenCode — resolved: template targets oh-my-opencode users (which is the user's environment)

---

## Work Objectives

### Core Objective
Create a complete, reusable project template directory that, when cloned and customized, provides OpenCode agents with all the structured context, workflows, and planning infrastructure needed to systematically build AI/Agent and CLI tool projects from scratch.

### Concrete Deliverables
- `AGENTS.md` — lightweight hub with on-demand workflow linking
- `opencode.json` — OpenCode configuration with selective instruction loading
- `docs/workflows/*.md` — 10 workflow instruction files (PIV loop + supporting)
- `docs/templates/prd-interview.md` — guided PRD generation prompt
- `docs/templates/prd-template.md` — manual fill-in PRD template
- `docs/auto/architecture.md` — auto-updating architecture doc template
- `docs/auto/changelog.md` — auto-updating changelog template
- `docs/auto/project-status.md` — auto-updating status/milestones template
- `docs/reference/README.md` — placeholder with instructions for tech-specific docs
- `.sisyphus/plans/` — directory for implementation plans
- `.gitignore` — sensible defaults for AI/Agent + CLI projects
- `README.md` — template usage guide

### Definition of Done
- [ ] All 20+ files exist in correct directory structure
- [ ] AGENTS.md links to all workflow files with explicit trigger conditions
- [ ] Each workflow file is self-contained and adapted for OpenCode tool ecosystem
- [ ] PRD interview prompt generates a complete PRD when used
- [ ] Setup prompt successfully guides through template customization
- [ ] Template can be cloned and used immediately for a new project

### Must Have
- All PIV loop phases represented (Prime, Plan, Execute, Validate, Review)
- Modular rules architecture (AGENTS.md hub + separate deep docs)
- On-demand context loading (not all files globbed into every session)
- PRD-first workflow
- Auto-documentation templates with agent update instructions
- Guided setup/customization experience

### Must NOT Have (Guardrails)
- NO technology-specific code or configuration (template is stack-agnostic)
- NO .claude/ directory or Claude Code-specific references
- NO bloated AGENTS.md (must stay under ~100 lines as a hub/index)
- NO auto-loading ALL workflow files via opencode.json instructions glob
- NO hardcoded project names, descriptions, or business logic
- NO assumptions about specific frameworks (FastAPI, React, etc.)
- NO reference doc content (only empty placeholders with instructions)

---

## Verification Strategy

> **ZERO HUMAN INTERVENTION** — ALL verification is agent-executed. No exceptions.

### Test Decision
- **Infrastructure exists**: NO (this is a template/documentation project, no code to test)
- **Automated tests**: None (no executable code)
- **Framework**: N/A

### QA Policy
Every task MUST include agent-executed QA scenarios verifying file existence, content completeness, and internal consistency.
Evidence saved to `.sisyphus/evidence/task-{N}-{scenario-slug}.{ext}`.

| Deliverable Type | Verification Tool | Method |
|------------------|-------------------|--------|
| Markdown files | Bash (cat, wc, grep) | Check file exists, has required sections, no placeholder text left |
| Directory structure | Bash (find, tree) | Verify all directories and files present |
| Cross-references | Bash (grep) | Verify all file paths referenced in AGENTS.md exist |
| Template completeness | Bash (grep) | Search for TODO/PLACEHOLDER markers that shouldn't remain |

---

## Execution Strategy

### Parallel Execution Waves

```
Wave 1 (Foundation — scaffold + core config):
├── Task 1: Create complete directory structure [quick]
├── Task 2: Create AGENTS.md hub file [writing]
├── Task 3: Create opencode.json [quick]
├── Task 4: Create .gitignore [quick]
└── Task 5: Create README.md template guide [writing]

Wave 2 (Workflow Documents — adapted PIV loop, MAX PARALLEL):
├── Task 6: docs/workflows/prime.md (depends: 1) [writing]
├── Task 7: docs/workflows/plan-feature.md (depends: 1) [deep]
├── Task 8: docs/workflows/execute.md (depends: 1) [writing]
├── Task 9: docs/workflows/validate.md (depends: 1) [writing]
├── Task 10: docs/workflows/code-review.md (depends: 1) [writing]
├── Task 11: docs/workflows/system-review.md (depends: 1) [writing]
├── Task 12: docs/workflows/commit.md (depends: 1) [quick]
├── Task 13: docs/workflows/bug-fix-rca.md (depends: 1) [writing]
└── Task 14: docs/workflows/implement-fix.md (depends: 1) [writing]

Wave 3 (Templates + Auto-docs, MAX PARALLEL):
├── Task 15: docs/templates/prd-interview.md (depends: 1) [deep]
├── Task 16: docs/templates/prd-template.md (depends: 1) [writing]
├── Task 17: docs/auto/architecture.md (depends: 1) [writing]
├── Task 18: docs/auto/changelog.md (depends: 1) [writing]
├── Task 19: docs/auto/project-status.md (depends: 1) [writing]
└── Task 20: docs/reference/README.md (depends: 1) [quick]

Wave 4 (Integration + Setup — ties everything together):
├── Task 21: docs/workflows/setup-project.md (depends: 2, 6-20) [deep]
└── Task 22: Update AGENTS.md with final cross-references (depends: 6-21) [writing]

Wave FINAL (After ALL tasks — independent review, 4 parallel):
├── Task F1: Plan compliance audit (oracle)
├── Task F2: Template completeness + consistency review (unspecified-high)
├── Task F3: Simulated usage QA — run setup prompt (unspecified-high)
└── Task F4: Scope fidelity check (deep)

Critical Path: Task 1 → Task 2 → Tasks 6-20 (parallel) → Task 21 → Task 22 → F1-F4
Parallel Speedup: ~65% faster than sequential
Max Concurrent: 9 (Wave 2)
```

### Dependency Matrix

| Task | Depends On | Blocks | Wave |
|------|------------|--------|------|
| 1 (scaffold) | — | 2-22 | 1 |
| 2 (AGENTS.md) | — | 21, 22 | 1 |
| 3 (opencode.json) | — | 22 | 1 |
| 4 (.gitignore) | — | — | 1 |
| 5 (README.md) | — | — | 1 |
| 6-14 (workflows) | 1 | 21, 22 | 2 |
| 15-20 (templates) | 1 | 21, 22 | 3 |
| 21 (setup prompt) | 2, 6-20 | 22 | 4 |
| 22 (AGENTS.md update) | 6-21 | F1-F4 | 4 |
| F1-F4 (verification) | 22 | — | FINAL |

### Agent Dispatch Summary

| Wave | # Parallel | Tasks → Agent Category |
|------|------------|----------------------|
| 1 | **5** | T1 → `quick`, T2 → `writing`, T3 → `quick`, T4 → `quick`, T5 → `writing` |
| 2 | **9** | T7 → `deep`, T6,T8-T11,T13-T14 → `writing`, T12 → `quick` |
| 3 | **6** | T15 → `deep`, T16-T19 → `writing`, T20 → `quick` |
| 4 | **2** | T21 → `deep`, T22 → `writing` |
| FINAL | **4** | F1 → `oracle`, F2-F3 → `unspecified-high`, F4 → `deep` |

---

## TODOs

- [x] 1. Create Complete Directory Structure

  **What to do**:
  - Create the full directory scaffold for the template:
    ```
    Project_template/
    ├── docs/
    │   ├── workflows/          # PIV loop + supporting workflow instructions
    │   ├── templates/          # PRD templates (interview + manual)
    │   ├── auto/               # Auto-updating documentation
    │   └── reference/          # Tech-specific best practices (empty placeholders)
    └── .sisyphus/
        └── plans/              # Implementation plans (already exists)
    ```
  - Create all directories with `mkdir -p`
  - Verify the structure with `tree` or `find`

  **Must NOT do**:
  - Do NOT create any .claude/ directory
  - Do NOT create any source code directories (src/, backend/, frontend/)

  **Recommended Agent Profile**:
  - **Category**: `quick`
    - Reason: Simple directory creation, no complex logic
  - **Skills**: []
    - No special skills needed for mkdir commands

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 1 (with Tasks 2, 3, 4, 5)
  - **Blocks**: Tasks 6-22
  - **Blocked By**: None

  **References**:
  **Pattern References**:
  - `https://github.com/coleam00/habit-tracker` — Original directory structure to adapt. We're replacing `.claude/commands/` with `docs/workflows/`, `.claude/reference/` with `docs/reference/`, `.claude/PRD.md` with `docs/templates/`, and `.agents/plans/` with `.sisyphus/plans/`

  **WHY Each Reference Matters**:
  - The coleam00 structure is our source blueprint — we're translating its organizational logic into OpenCode-native paths

  **Acceptance Criteria**:

  **QA Scenarios (MANDATORY):**

  ```
  Scenario: All directories exist after creation
    Tool: Bash
    Preconditions: Project_template/ directory exists (current working directory)
    Steps:
      1. Run: find . -type d | sort
      2. Assert output contains: ./docs, ./docs/workflows, ./docs/templates, ./docs/auto, ./docs/reference, ./.sisyphus, ./.sisyphus/plans
    Expected Result: All 7 directories listed in find output
    Failure Indicators: Any expected directory missing from output
    Evidence: .sisyphus/evidence/task-1-directories-exist.txt

  Scenario: No forbidden directories created
    Tool: Bash
    Preconditions: Directories created
    Steps:
      1. Run: find . -name ".claude" -type d
      2. Assert output is empty
      3. Run: find . -name "src" -o -name "backend" -o -name "frontend" -type d
      4. Assert output is empty
    Expected Result: Zero forbidden directories found
    Evidence: .sisyphus/evidence/task-1-no-forbidden-dirs.txt
  ```

  **Commit**: YES (groups with Wave 1)
  - Message: `feat(template): scaffold directory structure + core config files`
  - Files: all directories
  - Pre-commit: `find . -type d | sort`

- [x] 2. Create AGENTS.md Hub File

  **What to do**:
  - Create AGENTS.md at the project root as the lightweight "agent brain" hub
  - Structure it as an INDEX that points to deeper docs, NOT a comprehensive document itself
  - Must stay UNDER 100 lines total
  - Include these sections:
    1. **Project Overview** — 2-3 line placeholder for project description (user fills during setup)
    2. **Tech Stack** — placeholder section (user fills during setup)
    3. **Quick Commands** — common build/test/run commands placeholder
    4. **Workflow Index** — the KEY section: 1-2 line summary of each workflow + explicit trigger instruction:
       - "When starting a new session or unfamiliar with the codebase → read `docs/workflows/prime.md`"
       - "When planning a new feature or task → read `docs/workflows/plan-feature.md`"
       - "When implementing from a plan → read `docs/workflows/execute.md`"
       - "When done implementing → read `docs/workflows/validate.md`"
       - "When reviewing code quality → read `docs/workflows/code-review.md`"
       - "When analyzing process improvements → read `docs/workflows/system-review.md`"
       - "When making a commit → read `docs/workflows/commit.md`"
       - "When investigating a bug → read `docs/workflows/bug-fix-rca.md`"
       - "When implementing a bug fix from RCA → read `docs/workflows/implement-fix.md`"
       - "When setting up a new project from this template → read `docs/workflows/setup-project.md`"
    5. **Documentation Index** — links to auto-docs and reference docs:
       - "For current architecture → read `docs/auto/architecture.md`"
       - "For change history → read `docs/auto/changelog.md`"
       - "For project status and milestones → read `docs/auto/project-status.md`"
       - "For tech-specific best practices → see `docs/reference/`"
    6. **Code Conventions** — minimal placeholder (user fills during setup)
  - Critical design: AGENTS.md must use EXPLICIT "read [file]" instructions because OpenCode does NOT auto-follow file links from AGENTS.md

  **Must NOT do**:
  - Do NOT exceed 100 lines
  - Do NOT include full workflow instructions inline (only 1-2 line summaries + file paths)
  - Do NOT use @file syntax for linking (OpenCode won't auto-follow it)
  - Do NOT include technology-specific conventions (those go in docs/reference/)
  - Do NOT reference .claude/ or Claude Code anywhere

  **Recommended Agent Profile**:
  - **Category**: `writing`
    - Reason: Primary deliverable is a carefully structured markdown document with precise wording
  - **Skills**: []

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 1 (with Tasks 1, 3, 4, 5)
  - **Blocks**: Tasks 21, 22
  - **Blocked By**: None

  **References**:
  **Pattern References**:
  - `https://raw.githubusercontent.com/coleam00/habit-tracker/main/CLAUDE.md` — Source pattern. This is the Claude Code equivalent we're adapting. Note how it's concise (~130 lines) and uses a table to point to reference docs. Our AGENTS.md should be EVEN shorter (< 100 lines) since we're being more aggressive about keeping context minimal.

  **External References**:
  - Metis finding: "OpenCode does NOT auto-load @file references from AGENTS.md" — this is why every link must use explicit "read [path]" phrasing
  - Avthar's principle: keep CLAUDE.md concise, use "progressive disclosure" via linked docs

  **WHY Each Reference Matters**:
  - The CLAUDE.md shows the balance between being informative and being concise — we need to achieve the same but shorter
  - The Metis finding is a hard technical constraint that dictates our linking syntax

  **Acceptance Criteria**:

  **QA Scenarios (MANDATORY):**

  ```
  Scenario: AGENTS.md exists and is under 100 lines
    Tool: Bash
    Preconditions: File created
    Steps:
      1. Run: test -f AGENTS.md && echo "EXISTS" || echo "MISSING"
      2. Assert output: "EXISTS"
      3. Run: wc -l AGENTS.md
      4. Assert line count < 100
    Expected Result: File exists with fewer than 100 lines
    Failure Indicators: File missing OR line count >= 100
    Evidence: .sisyphus/evidence/task-2-agents-md-size.txt

  Scenario: All workflow files referenced in AGENTS.md
    Tool: Bash
    Preconditions: AGENTS.md created
    Steps:
      1. Run: grep -c "docs/workflows/" AGENTS.md
      2. Assert count >= 10 (one per workflow file)
      3. Run: grep -c "docs/auto/" AGENTS.md
      4. Assert count >= 3 (architecture, changelog, project-status)
      5. Run: grep -c "docs/reference/" AGENTS.md
      6. Assert count >= 1
    Expected Result: All workflow and documentation paths referenced
    Evidence: .sisyphus/evidence/task-2-cross-refs.txt

  Scenario: No auto-load syntax used
    Tool: Bash
    Preconditions: AGENTS.md created
    Steps:
      1. Run: grep -c "@file\|@import\|#include" AGENTS.md
      2. Assert count = 0
    Expected Result: Zero auto-load syntax patterns found
    Evidence: .sisyphus/evidence/task-2-no-autoload.txt
  ```

  **Commit**: YES (groups with Wave 1)
  - Message: `feat(template): scaffold directory structure + core config files`
  - Files: `AGENTS.md`

- [x] 3. Create opencode.json Configuration

  **What to do**:
  - Create `opencode.json` at project root
  - Include the `instructions` field pointing ONLY to always-needed context files (NOT all workflow files)
  - Recommended content:
    ```json
    {
      "instructions": [
        "docs/auto/project-status.md"
      ]
    }
    ```
  - project-status.md is the ONLY file that should auto-load because it tells the agent where the project left off
  - Workflow files are loaded on-demand via AGENTS.md instructions (not globbed)
  - Add a comment in README.md explaining WHY only project-status.md is auto-loaded

  **Must NOT do**:
  - Do NOT glob all workflow files: `"docs/workflows/*.md"` would bloat every session's context
  - Do NOT include technology-specific configuration

  **Recommended Agent Profile**:
  - **Category**: `quick`
    - Reason: Single small JSON file
  - **Skills**: []

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 1 (with Tasks 1, 2, 4, 5)
  - **Blocks**: Task 22
  - **Blocked By**: None

  **References**:
  **External References**:
  - Metis finding: `opencode.json` `instructions` field supports globs and relative paths — use sparingly for always-needed context only

  **Acceptance Criteria**:

  **QA Scenarios (MANDATORY):**

  ```
  Scenario: opencode.json is valid JSON with correct structure
    Tool: Bash
    Preconditions: File created
    Steps:
      1. Run: cat opencode.json | python3 -m json.tool
      2. Assert: valid JSON, no errors
      3. Run: python3 -c "import json; d=json.load(open('opencode.json')); print(len(d.get('instructions',[])))"
      4. Assert: output is "1" (only project-status.md)
    Expected Result: Valid JSON with exactly 1 instruction path
    Failure Indicators: JSON parse error OR more than 1 instruction path
    Evidence: .sisyphus/evidence/task-3-opencode-json.txt

  Scenario: No workflow files globbed in instructions
    Tool: Bash
    Preconditions: File created
    Steps:
      1. Run: grep "workflows" opencode.json
      2. Assert: no output (workflows should NOT be in instructions)
    Expected Result: Zero references to workflows directory
    Evidence: .sisyphus/evidence/task-3-no-workflow-glob.txt
  ```

  **Commit**: YES (groups with Wave 1)
  - Message: `feat(template): scaffold directory structure + core config files`
  - Files: `opencode.json`

- [x] 4. Create .gitignore

  **What to do**:
  - Create `.gitignore` with sensible defaults for AI/Agent + CLI tool projects
  - Include patterns for:
    - Python: `__pycache__/`, `*.pyc`, `.venv/`, `venv/`, `.env`, `*.egg-info/`
    - Node: `node_modules/`, `dist/`, `.next/`
    - General: `.DS_Store`, `*.swp`, `*.swo`, `.idea/`, `.vscode/` (but NOT .vscode/settings.json)
    - AI artifacts: `.sisyphus/evidence/` (evidence is ephemeral, not committed)
    - Database: `*.db`, `*.db-wal`, `*.db-shm`
    - Coverage: `.coverage`, `htmlcov/`, `coverage/`
    - Build: `build/`, `dist/`, `*.egg-info/`
  - Add comments explaining each section
  - Do NOT ignore `.sisyphus/plans/` (plans should be committed)
  - Do NOT ignore `docs/` (all docs are committed)

  **Must NOT do**:
  - Do NOT ignore .sisyphus/plans/ or docs/ directories
  - Do NOT include framework-specific ignores beyond the common ones listed

  **Recommended Agent Profile**:
  - **Category**: `quick`
    - Reason: Standard .gitignore creation
  - **Skills**: []

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 1 (with Tasks 1, 2, 3, 5)
  - **Blocks**: None
  - **Blocked By**: None

  **References**:
  **Pattern References**:
  - `https://raw.githubusercontent.com/coleam00/habit-tracker/main/.gitignore` — Source .gitignore (very minimal, only 4 lines). Ours should be more comprehensive since we're template-agnostic.

  **Acceptance Criteria**:

  **QA Scenarios (MANDATORY):**

  ```
  Scenario: .gitignore exists with key patterns
    Tool: Bash
    Preconditions: File created
    Steps:
      1. Run: test -f .gitignore && echo "EXISTS"
      2. Assert: "EXISTS"
      3. Run: grep -c "node_modules\|__pycache__\|\.env\|\.DS_Store" .gitignore
      4. Assert: count >= 4
    Expected Result: File exists with all essential ignore patterns
    Evidence: .sisyphus/evidence/task-4-gitignore.txt

  Scenario: Plans and docs NOT ignored
    Tool: Bash
    Steps:
      1. Run: grep "sisyphus/plans" .gitignore | grep -v "^#" | grep -v evidence
      2. Assert: no output (plans directory not ignored)
      3. Run: grep "^docs/" .gitignore
      4. Assert: no output (docs directory not ignored)
    Expected Result: Plans and docs directories are NOT in .gitignore
    Evidence: .sisyphus/evidence/task-4-not-ignored.txt
  ```

  **Commit**: YES (groups with Wave 1)
  - Message: `feat(template): scaffold directory structure + core config files`
  - Files: `.gitignore`

- [x] 5. Create README.md Template Guide

  **What to do**:
  - Create README.md explaining how to use the template
  - Sections:
    1. **What is this?** — 2-3 sentences explaining the template purpose
    2. **Quick Start** — Step-by-step: clone → run setup prompt → start building
    3. **Template Structure** — file tree with 1-line descriptions of each directory/file
    4. **Workflow Overview** — brief explanation of the PIV loop (Prime→Plan→Execute→Validate→Review) with a "when to use each" table
    5. **How It Works** — explain the AGENTS.md hub pattern: lightweight index + on-demand loading
    6. **Customizing the Template** — point to setup-project.md workflow
    7. **Key Principles** — bullet list of the 5 meta-skills (PRD-first, modular rules, command-ify, context reset, system evolution)
  - Include a mermaid diagram or ASCII art showing the workflow loop
  - Make it inviting and practical — this is the first thing users see

  **Must NOT do**:
  - Do NOT include technology-specific setup instructions
  - Do NOT make it longer than necessary (aim for scannable, not exhaustive)

  **Recommended Agent Profile**:
  - **Category**: `writing`
    - Reason: Primary deliverable is clear, well-structured documentation
  - **Skills**: []

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 1 (with Tasks 1, 2, 3, 4)
  - **Blocks**: None
  - **Blocked By**: None

  **References**:
  **Pattern References**:
  - `https://raw.githubusercontent.com/coleam00/habit-tracker/main/README.md` — Source README with PIV loop explanation and command tables. Adapt the structure but make it template-focused rather than project-specific.

  **Acceptance Criteria**:

  **QA Scenarios (MANDATORY):**

  ```
  Scenario: README has all required sections
    Tool: Bash
    Preconditions: File created
    Steps:
      1. Run: grep -c "^##" README.md
      2. Assert: count >= 6 (at least 6 sections)
      3. Run: grep -i "quick start\|workflow\|structure\|customiz" README.md | wc -l
      4. Assert: count >= 4
    Expected Result: README contains all key sections
    Evidence: .sisyphus/evidence/task-5-readme-sections.txt
  ```

  **Commit**: YES (groups with Wave 1)
  - Message: `feat(template): scaffold directory structure + core config files`
  - Files: `README.md`

- [x] 6. Create docs/workflows/prime.md — Context Loading Workflow

  **What to do**:
  - Adapt coleam00's `.claude/commands/core_piv_loop/prime.md` for OpenCode
  - Purpose: Build comprehensive understanding of the codebase at the start of a session
  - Structure:
    1. **Objective** — explain what priming achieves
    2. **Process**:
       - Step 1: Analyze project structure (use `Glob` and `Read` tools, not bash `tree`)
       - Step 2: Read core documentation (AGENTS.md, README.md, docs/auto/architecture.md, docs/auto/project-status.md)
       - Step 3: Identify and read key files (entry points, configs, schemas — use `LSP symbols` tool)
       - Step 4: Check current state (git log, git status)
    3. **Output Report** — template for the summary the agent should produce
  - Adapt all Claude Code-specific tool references to OpenCode equivalents:
    - `!git ls-files` → `Bash("git ls-files")`
    - `tree` → `Glob` + `Read` (OpenCode tools)
    - Reference LSP tools (lsp_symbols, lsp_goto_definition) where applicable

  **Must NOT do**:
  - Do NOT reference Claude Code, .claude/, or Claude-specific slash commands
  - Do NOT include project-specific file names (keep it generic/template-like)

  **Recommended Agent Profile**:
  - **Category**: `writing`
    - Reason: Adapting an existing document to new platform context
  - **Skills**: []

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 2 (with Tasks 7-14)
  - **Blocks**: Tasks 21, 22
  - **Blocked By**: Task 1

  **References**:
  **Pattern References**:
  - `https://raw.githubusercontent.com/coleam00/habit-tracker/main/.claude/commands/core_piv_loop/prime.md` — SOURCE document to adapt. Read this entirely. Preserve the structure and intent, but translate all tool references to OpenCode equivalents.

  **WHY This Reference Matters**:
  - This is the literal source we're adapting — the agent must read it to understand what to preserve vs what to change

  **Acceptance Criteria**:

  **QA Scenarios (MANDATORY):**

  ```
  Scenario: prime.md exists with correct structure
    Tool: Bash
    Preconditions: File created
    Steps:
      1. Run: test -f docs/workflows/prime.md && echo "EXISTS"
      2. Assert: "EXISTS"
      3. Run: grep -c "Objective\|Process\|Output" docs/workflows/prime.md
      4. Assert: count >= 3
    Expected Result: File exists with all required sections
    Evidence: .sisyphus/evidence/task-6-prime-structure.txt

  Scenario: No Claude Code references
    Tool: Bash
    Steps:
      1. Run: grep -i "claude\|\.claude\|slash command" docs/workflows/prime.md
      2. Assert: no output
    Expected Result: Zero Claude-specific references
    Evidence: .sisyphus/evidence/task-6-no-claude-refs.txt
  ```

  **Commit**: YES (groups with Wave 2)
  - Message: `feat(workflows): add PIV loop workflow documents`
  - Files: `docs/workflows/prime.md`

- [x] 7. Create docs/workflows/plan-feature.md — Feature Planning Workflow

  **What to do**:
  - Adapt coleam00's `.claude/commands/core_piv_loop/plan-feature.md` for OpenCode
  - This is the MOST CRITICAL workflow file — it drives the entire planning phase
  - Purpose: Transform a feature request into a comprehensive, self-contained implementation plan
  - Core principle to preserve: "Context is King" — plan must contain ALL info for one-pass implementation
  - Core principle to preserve: "We do NOT write code in this phase"
  - Structure (adapt from source, keep all 5 phases):
    1. **Phase 1: Feature Understanding** — user stories, complexity assessment
    2. **Phase 2: Codebase Intelligence Gathering** — use OpenCode tools:
       - `Glob` for file discovery
       - `Grep` / `ast_grep_search` for pattern recognition
       - `lsp_symbols` / `lsp_find_references` for dependency analysis
       - `Read` for examining files
       - `task(subagent_type="explore")` for deep codebase analysis
       - `task(subagent_type="librarian")` for external research
    3. **Phase 3: External Research** — use `librarian` agents, `google_search`, `context7` for docs
    4. **Phase 4: Deep Strategic Thinking** — edge cases, security, performance, maintainability
    5. **Phase 5: Plan Generation** — output format for .sisyphus/plans/{name}.md
  - The plan OUTPUT template should include:
    - Feature description + user story
    - Context references (files to read, with line numbers)
    - New files to create
    - Relevant documentation links
    - Patterns to follow (with code examples from codebase)
    - Step-by-step tasks with validation commands
    - Testing strategy
    - Acceptance criteria
    - Completion checklist
  - Output location: `.sisyphus/plans/{kebab-case-name}.md`

  **Must NOT do**:
  - Do NOT simplify the 5-phase structure — all phases are essential
  - Do NOT reference Claude-specific tools or slash commands
  - Do NOT hardcode any project-specific patterns

  **Recommended Agent Profile**:
  - **Category**: `deep`
    - Reason: This is the most complex and important workflow document. It needs careful adaptation of a 12KB source document while preserving all nuance and translating tool references.
  - **Skills**: []

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 2 (with Tasks 6, 8-14)
  - **Blocks**: Tasks 21, 22
  - **Blocked By**: Task 1

  **References**:
  **Pattern References**:
  - `https://raw.githubusercontent.com/coleam00/habit-tracker/main/.claude/commands/core_piv_loop/plan-feature.md` — SOURCE document (12,887 bytes). This is the FULL source to adapt. Read it ENTIRELY. The 5-phase structure, the plan output template, the quality criteria — ALL must be preserved and translated.

  **WHY This Reference Matters**:
  - This is the heart of the PIV loop. If this document is well-adapted, the entire template works. If it's weak, everything downstream suffers.

  **Acceptance Criteria**:

  **QA Scenarios (MANDATORY):**

  ```
  Scenario: plan-feature.md has all 5 planning phases
    Tool: Bash
    Preconditions: File created
    Steps:
      1. Run: grep -c "Phase [1-5]" docs/workflows/plan-feature.md
      2. Assert: count >= 5
      3. Run: grep -c "Feature Understanding\|Codebase Intelligence\|External Research\|Strategic Thinking\|Plan.*Generation" docs/workflows/plan-feature.md
      4. Assert: count >= 5
    Expected Result: All 5 phases present with correct names
    Evidence: .sisyphus/evidence/task-7-five-phases.txt

  Scenario: OpenCode tools referenced (not Claude tools)
    Tool: Bash
    Steps:
      1. Run: grep -c "Glob\|Grep\|ast_grep\|lsp_\|task(" docs/workflows/plan-feature.md
      2. Assert: count >= 5 (multiple OpenCode tool references)
      3. Run: grep -i "claude\|\.claude\|slash command" docs/workflows/plan-feature.md
      4. Assert: no output
    Expected Result: OpenCode tools used, no Claude references
    Evidence: .sisyphus/evidence/task-7-opencode-tools.txt

  Scenario: Plan output targets .sisyphus/plans/
    Tool: Bash
    Steps:
      1. Run: grep "sisyphus/plans" docs/workflows/plan-feature.md
      2. Assert: at least 1 match
    Expected Result: Plan output location correctly specified
    Evidence: .sisyphus/evidence/task-7-plan-output-path.txt
  ```

  **Commit**: YES (groups with Wave 2)
  - Message: `feat(workflows): add PIV loop workflow documents`
  - Files: `docs/workflows/plan-feature.md`

- [x] 8. Create docs/workflows/execute.md — Plan Execution Workflow

  **What to do**:
  - Adapt coleam00's `.claude/commands/core_piv_loop/execute.md` for OpenCode
  - Purpose: Execute an implementation plan step by step with verification
  - Structure:
    1. **Plan Input** — read the plan file from .sisyphus/plans/
    2. **Execution Instructions**:
       - Step 1: Read and understand the ENTIRE plan
       - Step 2: Execute tasks in order (use OpenCode tools: Write, Edit, Bash, etc.)
       - Step 3: Verify as you go (syntax, imports, types)
       - Step 4: Implement testing strategy from plan
       - Step 5: Run ALL validation commands from plan
    3. **Output Report** — completed tasks, files created/modified, test results, validation results
  - Emphasize: if any validation fails, fix before proceeding

  **Must NOT do**:
  - Do NOT reference Claude-specific tools or commands

  **Recommended Agent Profile**:
  - **Category**: `writing`
    - Reason: Adapting a shorter, simpler document
  - **Skills**: []

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 2 (with Tasks 6, 7, 9-14)
  - **Blocks**: Tasks 21, 22
  - **Blocked By**: Task 1

  **References**:
  **Pattern References**:
  - `https://raw.githubusercontent.com/coleam00/habit-tracker/main/.claude/commands/core_piv_loop/execute.md` — SOURCE document (2,231 bytes). Relatively short and straightforward to adapt.

  **Acceptance Criteria**:

  **QA Scenarios (MANDATORY):**

  ```
  Scenario: execute.md exists with execution steps
    Tool: Bash
    Steps:
      1. Run: test -f docs/workflows/execute.md && echo "EXISTS"
      2. Run: grep -c "Read.*plan\|Execute.*task\|Verify\|Validation\|Output" docs/workflows/execute.md
      3. Assert: count >= 4
    Expected Result: File exists with all execution phases
    Evidence: .sisyphus/evidence/task-8-execute-structure.txt
  ```

  **Commit**: YES (groups with Wave 2)
  - Message: `feat(workflows): add PIV loop workflow documents`
  - Files: `docs/workflows/execute.md`

- [x] 9. Create docs/workflows/validate.md — Full Validation Workflow

  **What to do**:
  - Adapt coleam00's `.claude/commands/validation/validate.md` for OpenCode
  - Purpose: Run comprehensive validation of the project (lint, tests, build, manual checks)
  - Make it GENERIC (not specific to any tech stack) by using a template structure:
    1. **Validation Levels** (the user fills in actual commands during project setup):
       - Level 1: Syntax & Linting — placeholder for linter command
       - Level 2: Type Checking — placeholder for type checker
       - Level 3: Unit Tests — placeholder for test runner
       - Level 4: Integration Tests — placeholder
       - Level 5: Build Verification — placeholder for build command
       - Level 6: Manual/Functional Validation — placeholder for curl/browser checks
    2. **Summary Report** — template for pass/fail summary with status indicators
  - Each level has a placeholder like `[COMMAND: Configure during project setup — e.g., "uv run ruff check ."]`

  **Must NOT do**:
  - Do NOT hardcode specific commands (no `uv run pytest`, no `npm run build`)
  - Do NOT include technology-specific validation steps

  **Recommended Agent Profile**:
  - **Category**: `writing`
  - **Skills**: []

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 2
  - **Blocks**: Tasks 21, 22
  - **Blocked By**: Task 1

  **References**:
  **Pattern References**:
  - `https://raw.githubusercontent.com/coleam00/habit-tracker/main/.claude/commands/validation/validate.md` — SOURCE. Note how it has backend lint, backend tests, coverage, frontend build, server validation. We need to GENERALIZE this into a stack-agnostic template.

  **Acceptance Criteria**:

  **QA Scenarios (MANDATORY):**

  ```
  Scenario: validate.md is stack-agnostic
    Tool: Bash
    Steps:
      1. Run: grep -i "fastapi\|react\|uv run\|npm run\|pytest" docs/workflows/validate.md
      2. Assert: matches are only in example/placeholder text (not hardcoded commands)
      3. Run: grep -c "Level\|Validation" docs/workflows/validate.md
      4. Assert: count >= 6
    Expected Result: Generic validation levels with placeholder commands
    Evidence: .sisyphus/evidence/task-9-validate-generic.txt
  ```

  **Commit**: YES (groups with Wave 2)
  - Message: `feat(workflows): add PIV loop workflow documents`
  - Files: `docs/workflows/validate.md`

- [x] 10. Create docs/workflows/code-review.md — Code Review Workflow

  **What to do**:
  - Adapt coleam00's `.claude/commands/validation/code-review.md` for OpenCode
  - Purpose: Technical code review on changed files focusing on bugs, security, performance, quality
  - Structure:
    1. **Review Philosophy** — simplicity, readability, every line justifies its existence
    2. **What to Review** — gather context first (read AGENTS.md, README.md, key files), then examine changes via git diff/status
    3. **Review Criteria** (preserve from source):
       - Logic Errors (off-by-one, incorrect conditionals, missing error handling)
       - Security Issues (injection, XSS, exposed secrets)
       - Performance Problems (N+1 queries, inefficient algorithms, memory leaks)
       - Code Quality (DRY violations, complexity, naming, type hints)
       - Adherence to Codebase Standards (docs/reference/ patterns)
    4. **Verify Issues Are Real** — run tests, confirm type errors, validate with context
    5. **Output Format** — save review to docs/reviews/{name}.md (adapt from .agents/code-reviews/)
  - Use OpenCode tools: `Bash("git diff")`, `Bash("git status")`, `Read`, `Grep`, `lsp_diagnostics`

  **Must NOT do**:
  - Do NOT reference /docs directory for standards (use docs/reference/ instead)

  **Recommended Agent Profile**:
  - **Category**: `writing`
  - **Skills**: []

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 2
  - **Blocks**: Tasks 21, 22
  - **Blocked By**: Task 1

  **References**:
  **Pattern References**:
  - `https://raw.githubusercontent.com/coleam00/habit-tracker/main/.claude/commands/validation/code-review.md` — SOURCE (2,595 bytes). Well-structured review workflow with severity levels and specific output format.

  **Acceptance Criteria**:

  **QA Scenarios (MANDATORY):**

  ```
  Scenario: code-review.md has review criteria
    Tool: Bash
    Steps:
      1. Run: grep -c "Logic\|Security\|Performance\|Quality\|Standards" docs/workflows/code-review.md
      2. Assert: count >= 5
    Expected Result: All 5 review categories present
    Evidence: .sisyphus/evidence/task-10-review-criteria.txt
  ```

  **Commit**: YES (groups with Wave 2)
  - Message: `feat(workflows): add PIV loop workflow documents`
  - Files: `docs/workflows/code-review.md`

- [x] 11. Create docs/workflows/system-review.md — Process Improvement Workflow

  **What to do**:
  - Adapt coleam00's `.claude/commands/validation/system-review.md` for OpenCode
  - Purpose: Meta-analysis of how well implementation followed the plan → suggest process improvements
  - This embodies Cole Medin's "system evolution mindset" — every failure improves the system
  - Structure:
    1. **Purpose** — NOT code review, but PROCESS review. "Looking for bugs in the process."
    2. **Context & Inputs** — plan file + execution report
    3. **Analysis Workflow**:
       - Step 1: Understand planned approach (from plan)
       - Step 2: Understand actual implementation (from execution report)
       - Step 3: Classify each divergence (Good ✅ vs Bad ❌)
       - Step 4: Trace root causes (unclear plan? missing context? missing validation?)
       - Step 5: Generate process improvements (AGENTS.md updates, workflow updates, new workflows)
    4. **Output Format** — save to docs/reviews/{feature-name}-system-review.md
  - Key output: concrete suggestions for updating AGENTS.md, workflow files, or creating new workflows

  **Must NOT do**:
  - Do NOT conflate with code review (this is process review)

  **Recommended Agent Profile**:
  - **Category**: `writing`
  - **Skills**: []

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 2
  - **Blocks**: Tasks 21, 22
  - **Blocked By**: Task 1

  **References**:
  **Pattern References**:
  - `https://raw.githubusercontent.com/coleam00/habit-tracker/main/.claude/commands/validation/system-review.md` — SOURCE (5,191 bytes). Rich document with divergence classification, root cause tracing, and specific improvement action suggestions.

  **Acceptance Criteria**:

  **QA Scenarios (MANDATORY):**

  ```
  Scenario: system-review.md has analysis workflow
    Tool: Bash
    Steps:
      1. Run: grep -c "Step\|Divergence\|Root Cause\|Improvement" docs/workflows/system-review.md
      2. Assert: count >= 4
    Expected Result: Analysis steps and output format present
    Evidence: .sisyphus/evidence/task-11-system-review.txt
  ```

  **Commit**: YES (groups with Wave 2)
  - Message: `feat(workflows): add PIV loop workflow documents`
  - Files: `docs/workflows/system-review.md`

- [x] 12. Create docs/workflows/commit.md — Commit Workflow

  **What to do**:
  - Adapt coleam00's `.claude/commands/commit.md` for OpenCode
  - Purpose: Create atomic commits with conventional commit tags
  - Structure:
    1. Check current changes: `git status`, `git diff HEAD`, `git status --porcelain`
    2. Stage relevant files
    3. Create commit with conventional prefix: `feat:`, `fix:`, `docs:`, `refactor:`, `test:`, `chore:`
    4. Include scope when applicable: `feat(auth): add login endpoint`
  - Keep it simple — this is a short workflow

  **Recommended Agent Profile**:
  - **Category**: `quick`
  - **Skills**: [`git-master`]

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 2
  - **Blocks**: Tasks 21, 22
  - **Blocked By**: Task 1

  **References**:
  **Pattern References**:
  - `https://raw.githubusercontent.com/coleam00/habit-tracker/main/.claude/commands/commit.md` — SOURCE (311 bytes). Very short — 5 lines.

  **Acceptance Criteria**:

  **QA Scenarios (MANDATORY):**

  ```
  Scenario: commit.md exists with conventional commit guidance
    Tool: Bash
    Steps:
      1. Run: grep -c "feat\|fix\|docs\|refactor\|test\|chore" docs/workflows/commit.md
      2. Assert: count >= 6
    Expected Result: All conventional commit types mentioned
    Evidence: .sisyphus/evidence/task-12-commit.txt
  ```

  **Commit**: YES (groups with Wave 2)
  - Message: `feat(workflows): add PIV loop workflow documents`
  - Files: `docs/workflows/commit.md`

- [x] 13. Create docs/workflows/bug-fix-rca.md — Root Cause Analysis Workflow

  **What to do**:
  - Adapt coleam00's `.claude/commands/github_bug_fix/rca.md` for OpenCode
  - Purpose: Systematic root cause analysis for bugs — investigate, document, propose fix
  - Structure:
    1. **Fetch Issue Details** — use `gh issue view` or read bug description
    2. **Search Codebase** — use Grep, ast_grep_search, lsp_find_references to find relevant code
    3. **Review Recent History** — git log for affected files
    4. **Investigate Root Cause** — analyze the code for the actual bug
    5. **Assess Impact** — scope, severity, workarounds
    6. **Propose Fix** — what needs changing, which files, testing needed
    7. **Output** — save RCA to docs/reviews/rca-{issue}.md

  **Recommended Agent Profile**:
  - **Category**: `writing`
  - **Skills**: []

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 2
  - **Blocks**: Tasks 21, 22
  - **Blocked By**: Task 1

  **References**:
  **Pattern References**:
  - `https://raw.githubusercontent.com/coleam00/habit-tracker/main/.claude/commands/github_bug_fix/rca.md` — SOURCE (4,654 bytes). Comprehensive RCA template with detailed output format.

  **Acceptance Criteria**:

  **QA Scenarios (MANDATORY):**

  ```
  Scenario: bug-fix-rca.md has investigation steps
    Tool: Bash
    Steps:
      1. Run: grep -c "Fetch\|Search\|Review\|Investigate\|Impact\|Propose\|Output" docs/workflows/bug-fix-rca.md
      2. Assert: count >= 5
    Expected Result: All investigation phases present
    Evidence: .sisyphus/evidence/task-13-rca.txt
  ```

  **Commit**: YES (groups with Wave 2)
  - Message: `feat(workflows): add PIV loop workflow documents`
  - Files: `docs/workflows/bug-fix-rca.md`

- [x] 14. Create docs/workflows/implement-fix.md — Bug Fix Implementation Workflow

  **What to do**:
  - Adapt coleam00's `.claude/commands/github_bug_fix/implement-fix.md` for OpenCode
  - Purpose: Implement a fix based on an RCA document, including tests and validation
  - Structure:
    1. **Read RCA Document** — understand the root cause and proposed fix
    2. **Implement Fix** — follow the proposed changes from RCA
    3. **Add Tests** — write tests that verify the fix and prevent regression
    4. **Run Validation** — execute validation commands from the project
    5. **Output** — summary of changes, tests added, validation results

  **Recommended Agent Profile**:
  - **Category**: `writing`
  - **Skills**: []

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 2
  - **Blocks**: Tasks 21, 22
  - **Blocked By**: Task 1

  **References**:
  **Pattern References**:
  - `https://raw.githubusercontent.com/coleam00/habit-tracker/main/.claude/commands/github_bug_fix/implement-fix.md` — SOURCE (5,354 bytes).

  **Acceptance Criteria**:

  **QA Scenarios (MANDATORY):**

  ```
  Scenario: implement-fix.md references RCA and includes testing
    Tool: Bash
    Steps:
      1. Run: grep -ic "RCA\|root cause\|test\|validation" docs/workflows/implement-fix.md
      2. Assert: count >= 4
    Expected Result: RCA reference and testing steps present
    Evidence: .sisyphus/evidence/task-14-implement-fix.txt
  ```

  **Commit**: YES (groups with Wave 2)
  - Message: `feat(workflows): add PIV loop workflow documents`
  - Files: `docs/workflows/implement-fix.md`

- [x] 15. Create docs/templates/prd-interview.md — Guided PRD Interview Prompt

  **What to do**:
  - Create a prompt that GUIDES the user through generating a PRD via AI-assisted questioning
  - This implements Avthar's "make the AI ask YOU questions" technique
  - Structure:
    1. **Introduction** — explain what this prompt does: "Paste this prompt and the AI will interview you to generate a complete PRD"
    2. **The Prompt** (the actual text the user pastes):
       - "I want to create a Product Requirements Document for a new project. Please interview me by asking one question at a time. Cover these areas:"
       - Product questions: What problem? Who is it for? What are the key user interactions? What's MVP vs future?
       - Technical questions: What tech stack? What architecture? What integrations? What constraints?
       - Scope questions: What's explicitly IN scope? What's explicitly OUT? What are the milestones?
       - "After gathering all answers, generate a complete PRD using the template at `docs/templates/prd-template.md`"
       - "Save the PRD to `docs/PRD.md`"
    3. **Tips** — advice on using this effectively (be specific, give examples, don't try to build everything at once)

  **Must NOT do**:
  - Do NOT make the prompt overly long or complex
  - Do NOT include technology-specific questions (keep generic)

  **Recommended Agent Profile**:
  - **Category**: `deep`
    - Reason: This is a meta-prompt (a prompt that generates a prompt interaction). Requires careful wording to elicit good responses from the AI.
  - **Skills**: []

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 3 (with Tasks 16-20)
  - **Blocks**: Tasks 21, 22
  - **Blocked By**: Task 1

  **References**:
  **Pattern References**:
  - `https://raw.githubusercontent.com/coleam00/habit-tracker/main/.claude/commands/create-prd.md` — SOURCE for PRD generation command (4,880 bytes). Has detailed PRD section structure.
  - Avthar's technique: "Ask the AI to ask you clarifying questions" during planning to surface missing decisions

  **Acceptance Criteria**:

  **QA Scenarios (MANDATORY):**

  ```
  Scenario: prd-interview.md contains the guided prompt
    Tool: Bash
    Steps:
      1. Run: test -f docs/templates/prd-interview.md && echo "EXISTS"
      2. Run: grep -c "interview\|question\|ask\|PRD\|product\|technical\|scope" docs/templates/prd-interview.md
      3. Assert: count >= 5
    Expected Result: File exists with interview prompt covering product, technical, and scope areas
    Evidence: .sisyphus/evidence/task-15-prd-interview.txt

  Scenario: Prompt references prd-template.md for output
    Tool: Bash
    Steps:
      1. Run: grep "prd-template.md" docs/templates/prd-interview.md
      2. Assert: at least 1 match
    Expected Result: Interview prompt references the template for output format
    Evidence: .sisyphus/evidence/task-15-template-ref.txt
  ```

  **Commit**: YES (groups with Wave 3)
  - Message: `feat(templates): add PRD system + auto-doc templates`
  - Files: `docs/templates/prd-interview.md`

- [x] 16. Create docs/templates/prd-template.md — Manual Fill-in PRD Template

  **What to do**:
  - Create a comprehensive PRD template with sections to fill in manually
  - Adapt from coleam00's `.claude/PRD.md` and the `create-prd.md` command structure
  - Sections (all with placeholder text and guidance):
    1. Executive Summary
    2. Mission + Core Principles
    3. Target Users (persona template)
    4. MVP Scope (In/Out with checkbox format)
    5. User Stories (As a/I want/So that format with examples)
    6. Core Architecture & Patterns
    7. Features (detailed breakdown)
    8. Technology Stack (table format)
    9. Security & Configuration
    10. API Specification (if applicable)
    11. Success Criteria (measurable)
    12. Implementation Phases (3-4 phases with deliverables)
    13. Future Considerations
    14. Risks & Mitigations (table format)
    15. Appendix (schema, dependencies, etc.)
  - Each section should have:
    - A brief explanation of what goes there
    - Example content showing the expected level of detail
    - Placeholder markers like `[YOUR PROJECT NAME]`, `[DESCRIBE THE PROBLEM]`

  **Must NOT do**:
  - Do NOT fill in actual project content (this is a TEMPLATE)
  - Do NOT use habit-tracker-specific examples (use generic ones)

  **Recommended Agent Profile**:
  - **Category**: `writing`
  - **Skills**: []

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 3
  - **Blocks**: Tasks 21, 22
  - **Blocked By**: Task 1

  **References**:
  **Pattern References**:
  - `https://raw.githubusercontent.com/coleam00/habit-tracker/main/.claude/PRD.md` — Example of a COMPLETED PRD (18,081 bytes). Use this to understand the expected depth and detail, but make the template generic.
  - `https://raw.githubusercontent.com/coleam00/habit-tracker/main/.claude/commands/create-prd.md` — PRD section structure and guidelines (4,880 bytes).

  **Acceptance Criteria**:

  **QA Scenarios (MANDATORY):**

  ```
  Scenario: prd-template.md has all 15 sections
    Tool: Bash
    Steps:
      1. Run: grep -c "^##" docs/templates/prd-template.md
      2. Assert: count >= 15
    Expected Result: At least 15 top-level sections
    Evidence: .sisyphus/evidence/task-16-prd-sections.txt

  Scenario: Template has placeholder markers, not hardcoded content
    Tool: Bash
    Steps:
      1. Run: grep -c "\[YOUR\|DESCRIBE\|REPLACE\|EXAMPLE\|TODO" docs/templates/prd-template.md
      2. Assert: count >= 5
    Expected Result: Multiple placeholder markers present
    Evidence: .sisyphus/evidence/task-16-placeholders.txt
  ```

  **Commit**: YES (groups with Wave 3)
  - Message: `feat(templates): add PRD system + auto-doc templates`
  - Files: `docs/templates/prd-template.md`

- [x] 17. Create docs/auto/architecture.md — Auto-Updating Architecture Doc

  **What to do**:
  - Create an architecture documentation template that agents UPDATE as the project evolves
  - Include at the top: an instruction block telling agents HOW and WHEN to update this doc
  - Structure:
    1. **Agent Instructions** (at top, in a blockquote):
       - "This document describes the current architecture. Update it whenever you: add a new module/service, change the directory structure, add a major dependency, or modify integration patterns."
    2. **System Overview** — high-level description placeholder
    3. **Architecture Diagram** — placeholder for ASCII/mermaid diagram
    4. **Directory Structure** — placeholder for file tree
    5. **Component Map** — table of modules/services with purpose and key files
    6. **Data Flow** — how data moves through the system
    7. **Key Design Decisions** — log of architectural choices with rationale
    8. **Dependencies** — table of external libraries with versions and purpose

  **Recommended Agent Profile**:
  - **Category**: `writing`
  - **Skills**: []

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 3
  - **Blocks**: Tasks 21, 22
  - **Blocked By**: Task 1

  **References**:
  **External References**:
  - Avthar's recommendation: `architecture.md` as one of the auto-updating documentation files

  **Acceptance Criteria**:

  **QA Scenarios (MANDATORY):**

  ```
  Scenario: architecture.md has agent update instructions
    Tool: Bash
    Steps:
      1. Run: grep -ic "update\|agent\|whenever\|modify" docs/auto/architecture.md
      2. Assert: count >= 3
    Expected Result: Clear agent update instructions at top of file
    Evidence: .sisyphus/evidence/task-17-architecture.txt
  ```

  **Commit**: YES (groups with Wave 3)
  - Message: `feat(templates): add PRD system + auto-doc templates`
  - Files: `docs/auto/architecture.md`

- [x] 18. Create docs/auto/changelog.md — Auto-Updating Changelog

  **What to do**:
  - Create a changelog template that agents UPDATE after each implementation session
  - Structure:
    1. **Agent Instructions**: "Add an entry after completing each feature, fix, or significant change. Use the format below. Most recent entries at top."
    2. **Format Template**:
       ```
       ## [Date] - [Brief Description]
       ### Added/Changed/Fixed/Removed
       - [Description of change]
       - Files affected: [list]
       ```
    3. **Example Entry** — one sample entry showing expected detail level

  **Recommended Agent Profile**:
  - **Category**: `writing`
  - **Skills**: []

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 3
  - **Blocks**: Tasks 21, 22
  - **Blocked By**: Task 1

  **Acceptance Criteria**:

  **QA Scenarios (MANDATORY):**

  ```
  Scenario: changelog.md has format template and instructions
    Tool: Bash
    Steps:
      1. Run: grep -c "Added\|Changed\|Fixed\|Removed\|agent\|entry" docs/auto/changelog.md
      2. Assert: count >= 4
    Expected Result: Changelog format and agent instructions present
    Evidence: .sisyphus/evidence/task-18-changelog.txt
  ```

  **Commit**: YES (groups with Wave 3)
  - Message: `feat(templates): add PRD system + auto-doc templates`
  - Files: `docs/auto/changelog.md`

- [x] 19. Create docs/auto/project-status.md — Auto-Updating Project Status

  **What to do**:
  - Create a project status template — this is the ONE file auto-loaded via opencode.json
  - Purpose: tells the agent where the project left off, what's done, what's next
  - Structure:
    1. **Agent Instructions**: "Update this file at the END of every work session. This file is auto-loaded into every session via opencode.json to give you immediate context."
    2. **Current Status** — what's working, what's in progress, what's blocked
    3. **Completed Milestones** — checkbox list of done items
    4. **Next Steps** — prioritized list of what to work on next
    5. **Known Issues** — any bugs or problems discovered
    6. **Session Log** — brief entry per work session: date, what was done, what's next

  **Must NOT do**:
  - Do NOT fill in project-specific content

  **Recommended Agent Profile**:
  - **Category**: `writing`
  - **Skills**: []

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 3
  - **Blocks**: Tasks 21, 22
  - **Blocked By**: Task 1

  **References**:
  **External References**:
  - Avthar's recommendation: project-status.md for tracking milestones and where you left off
  - This file is referenced in opencode.json (Task 3) as the only auto-loaded instruction file

  **Acceptance Criteria**:

  **QA Scenarios (MANDATORY):**

  ```
  Scenario: project-status.md has all sections including auto-load note
    Tool: Bash
    Steps:
      1. Run: grep -c "Current Status\|Completed\|Next Steps\|Known Issues\|Session Log" docs/auto/project-status.md
      2. Assert: count >= 5
      3. Run: grep -c "auto-loaded\|opencode.json\|every session" docs/auto/project-status.md
      4. Assert: count >= 1
    Expected Result: All sections present with auto-load explanation
    Evidence: .sisyphus/evidence/task-19-project-status.txt
  ```

  **Commit**: YES (groups with Wave 3)
  - Message: `feat(templates): add PRD system + auto-doc templates`
  - Files: `docs/auto/project-status.md`

- [x] 20. Create docs/reference/README.md — Reference Docs Placeholder

  **What to do**:
  - Create a README explaining what goes in docs/reference/ and how to populate it
  - Content:
    1. **Purpose** — "This directory contains technology-specific best practices and patterns for your project's tech stack."
    2. **What to Put Here** — examples: `python-best-practices.md`, `react-patterns.md`, `api-design-guide.md`
    3. **How to Create Reference Docs** — "Ask the AI to generate best practices docs for your specific technologies. Example prompt: 'Research best practices for [technology] and create a reference doc at docs/reference/[tech]-best-practices.md covering [patterns, anti-patterns, testing, common pitfalls].'"
    4. **How They're Used** — "AGENTS.md points agents to this directory. When working on a specific technology area, the agent will read the relevant reference doc."
    5. **Examples from coleam00** — mention that the source template had docs for FastAPI, SQLite, React, testing/logging, and deployment

  **Recommended Agent Profile**:
  - **Category**: `quick`
  - **Skills**: []

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 3
  - **Blocks**: Tasks 21, 22
  - **Blocked By**: Task 1

  **Acceptance Criteria**:

  **QA Scenarios (MANDATORY):**

  ```
  Scenario: Reference README explains purpose and usage
    Tool: Bash
    Steps:
      1. Run: test -f docs/reference/README.md && echo "EXISTS"
      2. Run: grep -c "purpose\|best practices\|reference\|example" docs/reference/README.md
      3. Assert: count >= 3
    Expected Result: README explains the reference docs system
    Evidence: .sisyphus/evidence/task-20-reference-readme.txt
  ```

  **Commit**: YES (groups with Wave 3)
  - Message: `feat(templates): add PRD system + auto-doc templates`
  - Files: `docs/reference/README.md`

- [x] 21. Create docs/workflows/setup-project.md — Guided Setup Workflow

  **What to do**:
  - Create the guided setup prompt that walks users through customizing the template for their specific project
  - This is the FIRST workflow a user runs after cloning the template
  - Structure:
    1. **Introduction** — "You've cloned the OpenCode Project Template. Let's customize it for your project."
    2. **Step-by-Step Setup Guide**:
       - Step 1: Initialize git repo (if not already) + initial commit of template
       - Step 2: Run PRD creation — either use `docs/templates/prd-interview.md` (guided) or fill in `docs/templates/prd-template.md` (manual). Save to `docs/PRD.md`
       - Step 3: Update AGENTS.md — fill in: project name, tech stack, quick commands, code conventions
       - Step 4: Update docs/auto/project-status.md — set initial milestones from PRD
       - Step 5: Update docs/auto/architecture.md — document initial architecture decisions from PRD
       - Step 6: Generate reference docs — based on chosen tech stack, create docs in docs/reference/
       - Step 7: Configure validation — update docs/workflows/validate.md with actual lint/test/build commands
       - Step 8: Set up environment — create .env.example, install dependencies, verify build
       - Step 9: Prime the agent — run the prime workflow to verify everything is working
       - Step 10: Plan first feature — use plan-feature workflow to plan the first piece of work
    3. **Checklist** — final verification that setup is complete
    4. **What's Next** — "You're ready to start building! Use the PIV loop: Prime → Plan → Execute → Validate → Review"

  **Must NOT do**:
  - Do NOT make assumptions about specific tech stacks in the steps
  - Do NOT skip the PRD step — it's foundational

  **Recommended Agent Profile**:
  - **Category**: `deep`
    - Reason: This ties together ALL other template files into a coherent guided experience. Requires understanding the full template ecosystem.
  - **Skills**: []

  **Parallelization**:
  - **Can Run In Parallel**: NO
  - **Parallel Group**: Wave 4 (sequential, after all content files exist)
  - **Blocks**: Task 22
  - **Blocked By**: Tasks 2, 6-20 (needs to reference all other files)

  **References**:
  **Pattern References**:
  - `https://raw.githubusercontent.com/coleam00/habit-tracker/main/.claude/commands/init-project.md` — SOURCE for project initialization concept (1,416 bytes). But our setup is much more comprehensive (template customization, not just dependency install).
  - Avthar's "Setup Phase" 7-step checklist: repo, env vars, CLAUDE.md, auto-docs, plugins, worktrees
  - All other template files in this plan — setup-project.md must reference them accurately

  **Acceptance Criteria**:

  **QA Scenarios (MANDATORY):**

  ```
  Scenario: setup-project.md references all key template files
    Tool: Bash
    Steps:
      1. Run: grep -c "AGENTS.md\|prd-interview\|prd-template\|architecture\|project-status\|validate\|prime\|plan-feature\|reference" docs/workflows/setup-project.md
      2. Assert: count >= 8 (references at least 8 other template files)
    Expected Result: Setup workflow references all key files
    Evidence: .sisyphus/evidence/task-21-setup-refs.txt

  Scenario: setup-project.md has 10 setup steps
    Tool: Bash
    Steps:
      1. Run: grep -c "Step [0-9]\|Step 10" docs/workflows/setup-project.md
      2. Assert: count >= 10
    Expected Result: All 10 setup steps present
    Evidence: .sisyphus/evidence/task-21-ten-steps.txt
  ```

  **Commit**: YES (groups with Wave 4)
  - Message: `feat(setup): add guided setup prompt + finalize AGENTS.md cross-refs`
  - Files: `docs/workflows/setup-project.md`

- [x] 22. Final AGENTS.md Cross-Reference Update

  **What to do**:
  - Re-read all created workflow, template, and auto-doc files
  - Update AGENTS.md to ensure every file path referenced actually exists
  - Verify the 1-2 line summaries accurately describe each file's purpose
  - Ensure all trigger conditions ("When [doing X], read [file]") are correct
  - Verify AGENTS.md still stays under 100 lines after updates
  - Add any missing cross-references discovered during Wave 2-3 creation

  **Must NOT do**:
  - Do NOT exceed 100 lines in AGENTS.md
  - Do NOT add full workflow content to AGENTS.md (keep it as an index)

  **Recommended Agent Profile**:
  - **Category**: `writing`
    - Reason: Final editing pass on the hub document
  - **Skills**: []

  **Parallelization**:
  - **Can Run In Parallel**: NO
  - **Parallel Group**: Wave 4 (after Task 21, after all files exist)
  - **Blocks**: F1-F4
  - **Blocked By**: Tasks 6-21

  **References**:
  - All files created in Tasks 1-21 — read each to verify cross-references

  **Acceptance Criteria**:

  **QA Scenarios (MANDATORY):**

  ```
  Scenario: Every path in AGENTS.md resolves to a real file
    Tool: Bash
    Steps:
      1. Run: grep -oP 'docs/\S+\.md' AGENTS.md | while read f; do test -f "$f" && echo "OK: $f" || echo "MISSING: $f"; done
      2. Assert: zero "MISSING" lines
    Expected Result: All referenced files exist
    Failure Indicators: Any line starting with "MISSING:"
    Evidence: .sisyphus/evidence/task-22-crossrefs-valid.txt

  Scenario: AGENTS.md still under 100 lines
    Tool: Bash
    Steps:
      1. Run: wc -l AGENTS.md
      2. Assert: line count < 100
    Expected Result: Under 100 lines
    Evidence: .sisyphus/evidence/task-22-agents-md-size.txt
  ```

  **Commit**: YES (groups with Wave 4)
  - Message: `feat(setup): add guided setup prompt + finalize AGENTS.md cross-refs`
  - Files: `AGENTS.md`

---

## Final Verification Wave

- [x] F1. **Plan Compliance Audit** — `oracle`
  Read the plan end-to-end. For each "Must Have": verify the file exists and contains the required content. For each "Must NOT Have": search the template for forbidden patterns (technology-specific code, .claude/ references, bloated AGENTS.md, hardcoded names). Check all cross-references in AGENTS.md resolve to real files. Compare deliverables list against actual files.
  Output: `Must Have [N/N] | Must NOT Have [N/N] | Tasks [N/N] | VERDICT: APPROVE/REJECT`

- [x] F2. **Template Completeness + Consistency Review** — `unspecified-high`
  Read every file in the template. Check: no leftover TODO/PLACEHOLDER markers, all workflow files follow consistent structure, all cross-references valid, AGENTS.md accurately describes each workflow, opencode.json instructions field points to correct files. Verify PRD template sections match PRD interview prompt questions.
  Output: `Files [N clean/N issues] | Cross-refs [N valid/N broken] | Consistency [N/N] | VERDICT`

- [x] F3. **Simulated Usage QA** — `unspecified-high`
  Simulate a user starting a new project: read setup-project.md, follow its steps mentally, verify each instruction is actionable and references real template files. Then simulate planning a feature: read plan-feature.md, verify it references correct auto-docs and plan output location. Test the PRD interview prompt for completeness.
  Output: `Setup flow [PASS/FAIL] | Planning flow [PASS/FAIL] | PRD flow [PASS/FAIL] | VERDICT`

- [x] F4. **Scope Fidelity Check** — `deep`
  For each task: read "What to do", read actual file content. Verify 1:1 — everything specified was created (no missing), nothing beyond spec was created (no creep). Check "Must NOT do" compliance across all files. Verify no technology-specific assumptions leaked in. Flag any AI slop (over-documentation, excessive comments, generic placeholder text that adds no value).
  Output: `Tasks [N/N compliant] | Scope [CLEAN/N issues] | VERDICT`

---

## Commit Strategy

| After Task(s) | Message | Files |
|------------|---------|-------|
| Wave 1 (1-5) | `feat(template): scaffold directory structure + core config files` | All Wave 1 files |
| Wave 2 (6-14) | `feat(workflows): add PIV loop workflow documents` | docs/workflows/*.md |
| Wave 3 (15-20) | `feat(templates): add PRD system + auto-doc templates` | docs/templates/*, docs/auto/*, docs/reference/ |
| Wave 4 (21-22) | `feat(setup): add guided setup prompt + finalize AGENTS.md cross-refs` | docs/workflows/setup-project.md, AGENTS.md |
| Final | `chore: template verified and ready for use` | Any final fixes |

---

## Success Criteria

### Verification Commands
```bash
# Verify all expected directories exist
find . -type d | sort

# Verify all expected files exist
find . -name "*.md" -o -name "*.json" -o -name ".gitignore" | sort

# Verify AGENTS.md is under 100 lines
wc -l AGENTS.md  # Expected: < 100

# Verify all file paths in AGENTS.md actually exist
grep -oP 'docs/\S+\.md' AGENTS.md | while read f; do test -f "$f" && echo "OK: $f" || echo "MISSING: $f"; done

# Verify no .claude/ references leaked in
grep -r "\.claude" docs/ AGENTS.md  # Expected: no output

# Verify no technology-specific assumptions
grep -ri "fastapi\|react\|django\|express\|next.js" docs/ AGENTS.md  # Expected: no output (except as examples in reference README)

# Verify no leftover placeholders
grep -ri "TODO\|PLACEHOLDER\|FIXME\|XXX" docs/ AGENTS.md  # Expected: no output (except intentional template markers)
```

### Final Checklist
- [ ] All "Must Have" present
- [ ] All "Must NOT Have" absent
- [ ] AGENTS.md is lightweight hub (< 100 lines)
- [ ] Every workflow file is self-contained
- [ ] Cross-references all resolve
- [ ] Template is immediately usable after clone
