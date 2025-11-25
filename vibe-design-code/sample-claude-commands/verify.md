# Verify Command

Run all quality checks to verify the codebase is in good state.

## Checks to Run

### 1. TypeScript
```bash
pnpm typecheck
```
Expected: No errors

### 2. Linting
```bash
pnpm lint
```
Expected: No errors or warnings

### 3. Unit Tests
```bash
pnpm test:unit
```
Expected: All tests pass

### 4. Format Check
```bash
pnpm format:check
```
Expected: All files formatted correctly

## Report Results

For each check:
- Status: PASS / FAIL
- If FAIL: List errors and suggested fixes

## Summary Format

```
## Verification Results

### TypeScript: [PASS/FAIL]
[Details if failed]

### ESLint: [PASS/FAIL]
[Details if failed]

### Unit Tests: [PASS/FAIL]
[Details if failed]

### Formatting: [PASS/FAIL]
[Details if failed]

### Overall: [READY/NOT READY]
```

Run verification now.
