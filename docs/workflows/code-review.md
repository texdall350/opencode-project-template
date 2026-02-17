# Code Review Workflow

## Review Philosophy
- Simplicity is the ultimate sophistication.
- Code is read more often than written.
- The best code is often the code you don't write.

## What to Review
Gather codebase context to understand standards and patterns. Examine:
- AGENTS.md
- README.md
- Documented standards in docs/reference/

Identify changed and new files using OpenCode tools:
- Bash: `git status`, `git diff HEAD`, `git ls-files --others --exclude-standard`
- Read: examine file contents
- Grep: search for patterns
- lsp_diagnostics: check for static analysis issues

Read each new and changed file in its entirety to understand the full context.

## Review Criteria
Analyze files for these five categories:

### 1. Logic Errors
- Off-by-one errors
- Incorrect conditionals
- Missing error handling
- Race conditions

### 2. Security Issues
- SQL injection vulnerabilities
- XSS vulnerabilities
- Insecure data handling
- Exposed secrets or API keys

### 3. Performance Problems
- N+1 queries
- Inefficient algorithms
- Memory leaks
- Unnecessary computations

### 4. Code Quality
- Violations of DRY principle
- Overly complex functions
- Poor naming
- Missing type hints or annotations

### 5. Adherence to Codebase Standards
- Adherence to standards in docs/reference/
- Linting, typing, and formatting standards
- Logging standards
- Testing standards

## Output Format
Save reviews to `docs/reviews/{descriptive-name}.md`.

### Format
**Stats:**
- Files Modified: 0
- Files Added: 0
- Files Deleted: 0
- New lines: 0
- Deleted lines: 0

**For each issue found:**
```
severity: critical|high|medium|low
file: path/to/file
line: 42
issue: [one-line description]
detail: [explanation of why this is a problem]
suggestion: [how to fix it]
```

If no issues are found: "Code review passed. No technical issues detected."

## Important
- Be specific with line numbers.
- Focus on real bugs rather than pure style.
- Suggest fixes for identified problems.
- Flag security issues as critical.
