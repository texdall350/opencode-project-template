# Bug Fix Implementation Workflow

Follow this workflow to implement a fix after a root cause analysis (RCA) has been completed.

## 1. Read RCA Document
Read the corresponding RCA document in `docs/reviews/rca-{issue-id}.md`. Understand the root cause, the proposed fix, and the testing requirements before writing any code.

## 2. Implement Fix
Modify the source code to resolve the bug based on the strategy outlined in the RCA.
- Follow existing code style and patterns.
- Keep changes atomic and focused on the fix.
- Ensure the fix addresses the root cause rather than just the symptoms.

## 3. Add Tests
Add tests that verify the fix and prevent future regressions.
- Create a test case that specifically reproduces the original bug.
- Add edge case tests related to the fix.
- Ensure all new tests pass.

## 4. Run Validation
Validate the changes using the project's validation workflow.
- Read `docs/workflows/validate.md` for specific instructions.
- Run linters, type checkers, and the full test suite.
- Ensure `lsp_diagnostics` are clean for all modified files.

## 5. Output
Document the implementation results.
- Summarize the changes made.
- List the tests added or updated.
- Confirm that all validation steps passed.
- Link the implementation to the original issue and RCA document.
