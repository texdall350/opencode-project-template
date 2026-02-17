# Execute: Implement from Plan

## Plan Input

Read and understand the entire plan before starting:
- Plan file: `.sisyphus/plans/{plan-name}.md`
- Tasks and dependencies
- Validation commands
- Testing strategy

## Execution Instructions

### 1. Read and Understand
- Read the entire plan carefully.
- Understand all tasks and their dependencies.
- Note the validation commands to run.
- Review the testing strategy.

### 2. Execute Tasks in Order
For each task in the plan:

#### a. Navigate to the task
- Identify the file and action required.
- Read existing related files if modifying.

#### b. Implement the task
- Follow the detailed specifications exactly.
- Maintain consistency with existing code patterns.
- Include proper type hints and documentation.
- Add structured logging where appropriate.

#### c. Verify as you go
- After each file change, check syntax.
- Ensure imports are correct.
- Verify types are properly defined.

### 3. Implement Testing Strategy
After completing implementation tasks:
- Create all test files specified in the plan.
- Implement all test cases mentioned.
- Follow the testing approach outlined.
- Ensure tests cover edge cases.

### 4. Run Validation Commands
Execute ALL validation commands from the plan in order. This is a critical step that must not be skipped.

```bash
# Run each command exactly as specified in the plan
```

If any command fails:
- Fix the issue.
- Re-run the command.
- Continue only when it passes.

### 5. Final Verification
Before finishing:
- ✅ All tasks from plan completed.
- ✅ All tests created and passing.
- ✅ All validation commands pass.
- ✅ Code follows project conventions.
- ✅ Documentation added or updated as needed.

## Output Report

Provide a summary of the execution:

### Completed Tasks
- List of all tasks completed.
- Files created (with paths).
- Files modified (with paths).

### Tests Added
- Test files created.
- Test cases implemented.
- Test results.

### Validation Results
```bash
# Include output from each validation command
```

### Ready for Review
- Confirm all changes are complete.
- Confirm all validations pass.
- Ready for the next workflow phase.
