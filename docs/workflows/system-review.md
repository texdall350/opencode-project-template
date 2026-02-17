# System Review Workflow

Perform a meta-level analysis of how well the implementation followed the plan and identify process improvements.

## Purpose

System review is NOT code review. You're not looking for bugs in the code. You're looking for bugs in the process.

**Your job:**

- Analyze plan adherence and divergence patterns.
- Identify which divergences were justified vs problematic.
- Surface process improvements that prevent future issues.
- Suggest updates to Layer 1 assets (AGENTS.md, workflow templates, commands).

**Philosophy (System Evolution Mindset):**

Every failure improves the system (rules, templates, commands) rather than just fixing the immediate bug.

- Good divergence reveals plan limitations → improve planning.
- Bad divergence reveals unclear requirements → improve communication.
- Repeated issues reveal missing automation → create commands.

## Context & Inputs

You'll analyze four key artifacts:

**AGENTS.md:**
Read this to understand the base instructions and project context.

**Generated Plan:**
Read this to understand what the agent was supposed to do.
Location: `.sisyphus/plans/{feature-name}.md`

**Workflow Files:**
Read `docs/workflows/plan-feature.md` and `docs/workflows/execute.md` to understand the processes that guided the work.

**Execution Evidence:**
Read the notepad files in `.sisyphus/notepads/{feature-name}/` and any task-specific evidence in `.sisyphus/evidence/` to understand what actually happened.

## Analysis Workflow

### Step 1: Understand Planned Approach

Read the generated plan and extract:

- What features were planned?
- What architecture was specified?
- What validation steps were defined?
- What patterns were referenced?

### Step 2: Understand Actual Implementation

Review the evidence and notepads to extract:

- What was implemented?
- What diverged from the plan?
- What challenges were encountered?
- What was skipped and why?

### Step 3: Classify Each Divergence

For each divergence identified, classify as:

**Good Divergence ✅** (Justified):

- Plan assumed something that didn't exist in the codebase.
- Better pattern discovered during implementation.
- Performance optimization needed.
- Security issue discovered that required a different approach.

**Bad Divergence ❌** (Problematic):

- Ignored explicit constraints in plan.
- Created new architecture instead of following existing patterns.
- Took shortcuts that introduce technical debt.
- Misunderstood requirements.

### Step 4: Trace Root Causes

For each problematic divergence, identify the root cause:

- Was the plan unclear? Where and why?
- Was context missing? Where and why?
- Was validation missing? Where and why?
- Was a manual step repeated? Where and why?

### Step 5: Generate Process Improvements

Based on patterns across divergences, suggest:

- **AGENTS.md updates:** Universal patterns or anti-patterns to document.
- **Workflow updates:** Instructions that need clarification or missing steps.
- **New workflows:** Manual processes that should be automated.
- **Validation additions:** Checks that would catch issues earlier.

## Output Format

Save your analysis to: `docs/reviews/{feature-name}-system-review.md`

### Report Structure:

#### Meta Information

- Plan reviewed: [path to plan]
- Execution artifacts: [paths to evidence/notepads]
- Date: [current date]

#### Overall Alignment Score: __/10

Scoring guide:

- 10: Perfect adherence, all divergences justified.
- 7-9: Minor justified divergences.
- 4-6: Mix of justified and problematic divergences.
- 1-3: Major problematic divergences.

#### Divergence Analysis

For each divergence:

```yaml
divergence: [what changed]
planned: [what plan specified]
actual: [what was implemented]
reason: [stated reason]
classification: good ✅ | bad ❌
justified: yes/no
root_cause: [unclear plan | missing context | etc]
```

#### Pattern Compliance

Assess adherence to documented patterns:

- [ ] Followed codebase architecture
- [ ] Used documented patterns (from AGENTS.md)
- [ ] Applied testing patterns correctly
- [ ] Met validation requirements

#### System Improvement Actions

Based on analysis, recommend specific actions:

**Update AGENTS.md:**

- [ ] Document [pattern X] discovered during implementation.
- [ ] Add anti-pattern warning for [Y].
- [ ] Clarify [technology constraint Z].

**Update Workflows:**

- [ ] Add instruction for [missing step] to [workflow file].
- [ ] Clarify [ambiguous instruction] in [workflow file].
- [ ] Add validation requirement for [X] to [workflow file].

**New Workflow Creation:**

- [ ] Create `docs/workflows/[name].md` for [manual process repeated 3+ times].

#### Key Learnings

**What worked well:**

- [specific things that went smoothly]

**What needs improvement:**

- [specific process gaps identified]

**For next implementation:**

- [concrete improvements to try]
