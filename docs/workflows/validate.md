# Validation Workflow

This workflow ensures the project maintains high quality standards through automated and manual checks. Execute these levels in sequence to verify changes before committing or merging.

## 1. Syntax & Linting
Checks code style, formatting, and basic syntax errors.

**Command:**
```bash
[COMMAND: Configure during setup — e.g., "npm run lint" or "ruff check ."]
```

**Expected Output:** Clean output with no errors or warnings.

## 2. Type Checking
Verifies type safety and consistency across the codebase.

**Command:**
```bash
[COMMAND: Configure during setup — e.g., "tsc --noEmit" or "mypy ."]
```

**Expected Output:** Success message indicating no type mismatches found.

## 3. Unit Tests
Validates individual components and functions in isolation.

**Command:**
```bash
[COMMAND: Configure during setup — e.g., "npm test" or "pytest tests/unit"]
```

**Expected Output:** All unit tests pass.

## 4. Integration Tests
Verifies that different parts of the system work together correctly.

**Command:**
```bash
[COMMAND: Configure during setup — e.g., "npm run test:integration" or "pytest tests/integration"]
```

**Expected Output:** All integration tests pass.

## 5. Build Verification
Ensures the project compiles or builds successfully for production.

**Command:**
```bash
[COMMAND: Configure during setup — e.g., "npm run build" or "go build ./..."]
```

**Expected Output:** Build completes without errors, generating necessary artifacts.

## 6. Manual/Functional Validation
Perform manual checks on the running application or verify critical user paths.

**Command:**
```bash
[COMMAND: Configure during setup — e.g., "Start local server and verify /api/health endpoint"]
```

**Expected Output:** Application behaves as expected under manual observation.

---

## Summary Report Template

After completing the validation levels, provide a summary in the following format:

### Validation Summary
- **Linting:** [PASS/FAIL]
- **Type Check:** [PASS/FAIL]
- **Unit Tests:** [PASS/FAIL] (X passed, Y failed)
- **Integration Tests:** [PASS/FAIL]
- **Build:** [PASS/FAIL]
- **Manual Check:** [PASS/FAIL]

**Overall Status:** [SUCCESS/FAILURE]

**Notes:**
- [List any warnings or specific issues encountered]
