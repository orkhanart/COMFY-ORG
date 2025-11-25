# Bug Fix Command

Systematically diagnose and fix a bug in the codebase.

## Process

### 1. Understand the Bug
Gather information:
- What is the expected behavior?
- What is the actual behavior?
- Steps to reproduce
- Error messages (if any)
- Affected files/components

### 2. Locate the Issue
- Search for relevant code
- Read related files
- Check recent changes (`git log`, `git blame`)
- Look for similar patterns that work correctly

### 3. Diagnose Root Cause
Before fixing:
- Understand WHY the bug occurs
- Identify the root cause, not just symptoms
- Consider if there are related issues

### 4. Plan the Fix
- Describe the fix approach
- List files to modify
- Consider edge cases
- Think about regression potential

### 5. Implement the Fix
- Make minimal, focused changes
- Don't refactor unrelated code
- Add defensive checks if needed

### 6. Verify the Fix
```bash
# Run type checking
pnpm typecheck

# Run linting
pnpm lint

# Run related tests
pnpm test:unit -- path/to/related.test.ts

# If E2E test exists
pnpm test:browser -- --grep "related test"
```

### 7. Add Regression Test
- Add a test that would have caught this bug
- Verify test fails without fix
- Verify test passes with fix

## Quality Checklist
- [ ] Root cause identified
- [ ] Fix is minimal and focused
- [ ] No `any` types introduced
- [ ] TypeScript compiles
- [ ] Existing tests pass
- [ ] Regression test added
- [ ] No unrelated changes

## Bug Description: $ARGUMENTS
