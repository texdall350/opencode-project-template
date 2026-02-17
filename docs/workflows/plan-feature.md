---
description: "Create comprehensive feature plan with deep codebase analysis and research"
---

# Plan a feature

## Feature: $ARGUMENTS

## Mission

Transform a feature request into a **comprehensive implementation plan** through systematic codebase analysis, external research, and strategic planning.

Core principle: we do NOT write code in this phase. The goal is to create a context-rich implementation plan that enables one-pass implementation success for an execution agent.

Key philosophy: Context is King. The plan must contain ALL information needed for implementation (patterns, mandatory reading, documentation, validation commands) so the execution agent succeeds on the first attempt.

## Planning process

### Phase 1: Feature Understanding

Deep feature analysis:

- Extract the core problem being solved
- Identify user value and business impact
- Determine feature type: New Capability/Enhancement/Refactor/Bug Fix
- Assess complexity: Low/Medium/High
- Map affected systems and components

Create user story format (or refine if a story was provided):

```text
As a <type of user>
I want to <action/goal>
So that <benefit/value>
```

### Phase 2: Codebase Intelligence Gathering (with OpenCode tools)

Use specialized agents and parallel analysis where it increases signal. Prefer collecting concrete, linkable references (file paths, symbols, commands).

OpenCode tool equivalents to use in this phase:

- File discovery: `Glob`
- Text search: `Grep`
- AST-aware search: `ast_grep_search`
- Symbol intelligence: `lsp_symbols`, `lsp_goto_definition`, `lsp_find_references`
- Deep repo analysis: `call_omo_agent` with `subagent_type="explore"`

Note: some workflows shorthand this as `task(explore)`; in OpenCode use `call_omo_agent(subagent_type="explore", ...)`.

1. Project structure analysis

- Detect primary language(s), frameworks, and runtime versions
- Map directory structure and architectural patterns
- Identify service/component boundaries and integration points
- Locate configuration files (`pyproject.toml`, `package.json`, `go.mod`, etc.)
- Find environment setup, build, lint, and test processes

2. Pattern recognition (use subagents when beneficial)

- Search for similar implementations in the codebase
- Identify coding conventions:
  - Naming patterns (CamelCase, snake_case, kebab-case)
  - File organization and module structure
  - Error handling approaches
  - Logging patterns and standards
- Extract common patterns for the feature's domain
- Document anti-patterns to avoid
- Check for project-specific rules and conventions:
  - `AGENTS.md`
  - `docs/workflows/*`
  - `opencode.json`

3. Dependency analysis

- Catalog external libraries relevant to the feature
- Understand how libraries are integrated (imports, configs, initialization)
- Find relevant internal docs in `docs/` and other reference directories
- Note library versions and compatibility requirements

4. Testing patterns

- Identify test framework and structure (pytest, jest, vitest, go test, etc.)
- Find similar test examples for reference
- Understand test organization (unit vs integration)
- Note coverage requirements and testing standards

5. Integration points

- Identify existing files that need updates
- Determine new files that need creation and their locations
- Map router/API registration patterns
- Understand database/model patterns if applicable
- Identify authentication/authorization patterns if relevant

Clarify ambiguities:

- If requirements are unclear at this point, pause and request clarification before continuing
- Collect specific implementation preferences (libraries, approaches, patterns)
- Resolve architectural decisions before proceeding to external research

### Phase 3: External Research

Use specialized subagents when beneficial for external research.

OpenCode tools to use in this phase:

- Web research: `google_search`, `webfetch`
- Library docs: `context7_resolve-library-id`, `context7_query-docs`
- Research agent: `call_omo_agent` with `subagent_type="librarian"`

Note: some workflows shorthand this as `task(librarian)`; in OpenCode use `call_omo_agent(subagent_type="librarian", ...)`.

Documentation gathering:

- Research latest library versions and best practices
- Find official documentation with specific section anchors
- Locate implementation examples and tutorials
- Identify common gotchas and known issues
- Check for breaking changes and migration guides

Technology trends:

- Research current best practices for the technology stack
- Find relevant blog posts, guides, or case studies
- Identify performance optimization patterns
- Document security considerations

Compile research references:

```markdown
## Relevant Documentation

- [Library Official Docs](https://example.com/docs#section)
  - Specific feature implementation guide
  - Why: Needed for X functionality
- [Framework Guide](https://example.com/guide#integration)
  - Integration patterns section
  - Why: Shows how to connect components
```

### Phase 4: Deep Strategic Thinking

Think harder about:

- How does this feature fit into the existing architecture?
- What are the critical dependencies and order of operations?
- What could go wrong? (Edge cases, race conditions, errors)
- How will this be tested comprehensively?
- What performance implications exist?
- Are there security considerations?
- How maintainable is this approach?

Design decisions:

- Choose between alternative approaches with clear rationale
- Design for extensibility and future modifications
- Plan for backward compatibility if needed
- Consider scalability implications

### Phase 5: Plan Generation

Create the implementation plan with the following structure.

IMPORTANT:

- The plan must target `.sisyphus/plans/{kebab-case-name}.md`
- The plan must be implementation-ready for a one-pass execution agent
- Include concrete codebase references and executable validation commands

Plan output template (fill this in for the execution agent):

```markdown
# Feature: <feature-name>

The following plan should be complete, but validate documentation, codebase patterns, and task sanity before implementing.

Pay special attention to naming of existing utils, types, and models. Import from the correct files.

## Feature Description

<Detailed description of the feature, its purpose, and value to users>

## User Story

As a <type of user>
I want to <action/goal>
So that <benefit/value>

## Problem Statement

<Clearly define the specific problem or opportunity this feature addresses>

## Solution Statement

<Describe the proposed solution approach and how it solves the problem>

## Feature Metadata

**Feature Type**: [New Capability/Enhancement/Refactor/Bug Fix]
**Estimated Complexity**: [Low/Medium/High]
**Primary Systems Affected**: [List of main components/services]
**Dependencies**: [External libraries or services required]

---

## CONTEXT REFERENCES

### Relevant Codebase Files (MUST READ BEFORE IMPLEMENTING)

List files with line numbers and relevance.

- `path/to/file.py` (lines 15-45) - Why: Contains pattern for X that we'll mirror
- `path/to/model.py` (lines 100-120) - Why: Data model structure to follow
- `path/to/test_file.py` - Why: Test pattern example

### New Files to Create

- `path/to/new_service.py` - Service implementation for X functionality
- `path/to/new_model.py` - Data model for Y resource
- `tests/path/to/test_new_service.py` - Unit tests for new service

### Relevant Documentation (READ BEFORE IMPLEMENTING)

- [Documentation Link 1](https://example.com/doc1#section)
  - Specific section: Authentication setup
  - Why: Required for implementing secure endpoints
- [Documentation Link 2](https://example.com/doc2#integration)
  - Specific section: Database integration
  - Why: Shows proper async database patterns

### Patterns to Follow

Include specific patterns extracted from the codebase. Prefer actual code snippets from the project.

**Naming conventions:**

**Error handling:**

**Logging pattern:**

**Other relevant patterns:**

---

## IMPLEMENTATION PLAN

### Phase 1: Foundation

<Describe foundational work needed before main implementation>

Tasks:

- Set up base structures (schemas, types, interfaces)
- Configure necessary dependencies
- Create foundational utilities or helpers

### Phase 2: Core Implementation

<Describe the main implementation work>

Tasks:

- Implement core business logic
- Create service layer components
- Add API endpoints or interfaces
- Implement data models

### Phase 3: Integration

<Describe how feature integrates with existing functionality>

Tasks:

- Connect to existing routers/handlers
- Register new components
- Update configuration files
- Add middleware/interceptors if needed

### Phase 4: Testing & Validation

<Describe testing approach>

Tasks:

- Implement unit tests for each component
- Create integration tests for feature workflow
- Add edge case tests
- Validate against acceptance criteria

---

## STEP-BY-STEP TASKS

IMPORTANT: Execute every task in order, top to bottom. Each task is atomic and independently testable.

### Task Format Guidelines

Use information-dense keywords for clarity:

- **CREATE**: New files or components
- **UPDATE**: Modify existing files
- **ADD**: Insert new functionality into existing code
- **REMOVE**: Delete deprecated code
- **REFACTOR**: Restructure without changing behavior
- **MIRROR**: Copy pattern from elsewhere in codebase

### {ACTION} {target_file}

- **IMPLEMENT**: {Specific implementation detail}
- **PATTERN**: {Reference to existing pattern - file:line}
- **IMPORTS**: {Required imports and dependencies}
- **GOTCHA**: {Known issues or constraints to avoid}
- **VALIDATE**: `{executable validation command}`

<Continue with all tasks in dependency order...>

---

## TESTING STRATEGY

<Define testing approach based on the project's test framework and patterns discovered during research>

### Unit Tests

<Scope and requirements based on project standards>

Design unit tests with fixtures and assertions following existing testing approaches.

### Integration Tests

<Scope and requirements based on project standards>

### Edge Cases

<List specific edge cases that must be tested for this feature>

---

## VALIDATION COMMANDS

Define validation commands based on the project's tools discovered in Phase 2. Execute every command to ensure zero regressions.

### Level 1: Syntax & Style

<Project-specific linting and formatting commands>

### Level 2: Unit Tests

<Project-specific unit test commands>

### Level 3: Integration Tests

<Project-specific integration test commands>

### Level 4: Manual Validation

<Feature-specific manual testing steps - API calls, UI testing, etc.>

### Level 5: Additional Validation (Optional)

<Additional tooling if available>

---

## ACCEPTANCE CRITERIA

List specific, measurable criteria that must be met for completion.

- [ ] Feature implements all specified functionality
- [ ] All validation commands pass with zero errors
- [ ] Unit test coverage meets requirements (if applicable)
- [ ] Integration tests verify end-to-end workflows (if applicable)
- [ ] Code follows project conventions and patterns
- [ ] No regressions in existing functionality
- [ ] Documentation is updated (if applicable)
- [ ] Performance meets requirements (if applicable)
- [ ] Security considerations addressed (if applicable)

---

## COMPLETION CHECKLIST

- [ ] All tasks completed in order
- [ ] Each task validation passed immediately
- [ ] All validation commands executed successfully
- [ ] Full test suite passes (unit + integration, if applicable)
- [ ] No linting or type checking errors
- [ ] Manual testing confirms the feature works
- [ ] Acceptance criteria all met
- [ ] Code reviewed for quality and maintainability

---

## NOTES

<Additional context, design decisions, trade-offs>
```

## Output format

Filename: `.sisyphus/plans/{kebab-case-descriptive-name}.md`

- Replace `{kebab-case-descriptive-name}` with a short, descriptive feature name
- Examples: `add-user-authentication.md`, `implement-search-api.md`, `refactor-database-layer.md`

Directory: create `.sisyphus/plans/` if it does not exist.

## Quality criteria

Use this as a final quality gate before handing off:

- [ ] Context completeness: patterns, integration points, gotchas, and exact file references (with line numbers)
- [ ] External research: official docs linked with section anchors and version notes
- [ ] Task list: dependency-ordered, atomic, independently testable, each with an executable validation command
- [ ] Consistency: mirrors existing conventions; any new pattern has explicit rationale
- [ ] Validation: includes lint/typecheck/tests/build (as applicable) plus minimal manual verification steps

## Success metrics

One-pass implementation: execution agent completes without additional research/clarification.

No prior knowledge test: someone unfamiliar with the codebase can implement using only the plan.

Confidence score: #/10.

## Report

After creating the plan, provide:

- Summary of feature and approach
- Full path to created plan file
- Complexity assessment
- Key implementation risks or considerations
- Confidence score for one-pass success

## Agent usage reminder (OpenCode)

Use background agents for parallel discovery and research. If you see `task(explore)` / `task(librarian)` in older templates, use `call_omo_agent`.

```text
call_omo_agent(subagent_type="explore", prompt="Find all files matching pattern X", run_in_background=true)
call_omo_agent(subagent_type="librarian", prompt="Lookup official documentation for Z and summarize gotchas", run_in_background=true)
```
