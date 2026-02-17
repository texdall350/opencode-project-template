# Root Cause Analysis Workflow

This workflow guides the investigation and documentation of bugs. It focuses on identifying the root cause, assessing impact, and planning a fix.

## Investigation Process

### 1. Fetch Issue Details
Use GitHub CLI to retrieve information about the issue. This includes the title, description, labels, and any discussion.

**Tools:** `gh issue view {issue-id}`

### 2. Search Codebase
Identify relevant code mentioned in the issue. Find functions, classes, or modules that interact with the problematic area.

**Tools:** `Grep`, `ast_grep`

### 3. Review Recent History
Check recent changes to the affected areas to see if a recent commit introduced the bug.

**Tools:** `Bash(git log)`

### 4. Investigate Root Cause
Analyze the code to determine why the bug occurs. Consider logic errors, edge cases, missing validation, or incorrect assumptions.

**Tools:** `lsp_find_references`, `ast_grep`, `Read`

### 5. Assess Impact
Determine how widespread the issue is and what features are affected. Check for potential data corruption or security risks.

### 6. Propose Fix
Design a solution. Identify the files to modify and the strategy for the fix. Consider risks and side effects.

### 7. Output
Document the findings in a new RCA report.

**Output Location:** `docs/reviews/rca-{issue-id}.md`

---

## RCA Document Template

The following structure must be used for the RCA document:

### Issue Summary
- **Issue ID**:
- **Title**:
- **Severity**:
- **Status**:

### Problem Description
A clear description of the issue, including expected versus actual behavior.

### Reproduction Steps
1. [Step 1]
2. [Step 2]
3. [Observation]

### Root Cause Analysis
- **Affected Components**: Files and functions involved.
- **Analysis**: Detailed explanation of why the issue occurs.
- **Code Snippet**: The problematic code block.

### Impact Assessment
- **Scope**: Extent of the issue.
- **Affected Features**: Features impacted by this bug.
- **Risk**: Any data or security concerns.

### Proposed Fix
- **Strategy**: High-level approach.
- **Files to Modify**: List of files and planned changes.
- **Testing Requirements**: How to verify the fix.

### Implementation Plan
A brief overview of the steps to implement the fix.
