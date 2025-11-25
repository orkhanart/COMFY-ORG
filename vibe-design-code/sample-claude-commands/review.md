# Code Review Command

Review the recent changes for quality, security, and adherence to project standards.

## Review Process

### 1. Get Changes
Run: `git diff HEAD~1` or `git diff main`

### 2. Check for Common Issues

#### Type Safety
- [ ] No `any` types introduced
- [ ] No `as any` type assertions
- [ ] Proper null/undefined handling
- [ ] Correct TypeScript generics

#### Vue Patterns
- [ ] Using Composition API with `<script setup>`
- [ ] Props properly typed with `defineProps<>()`
- [ ] Emits properly typed with `defineEmits<>()`
- [ ] Using `cn()` for class merging (not `:class="[]"`)
- [ ] No `dark:` tailwind variants

#### Security
- [ ] No XSS vulnerabilities (v-html with user content)
- [ ] No command injection
- [ ] No hardcoded secrets
- [ ] Input validation present

#### Code Quality
- [ ] No unused imports/variables
- [ ] No console.log statements
- [ ] Proper error handling
- [ ] Clear naming conventions
- [ ] Comments only where necessary

### 3. Run Quality Checks
```bash
pnpm typecheck
pnpm lint
pnpm test:unit
```

### 4. Provide Feedback
For each issue found:
- File and line number
- Description of the issue
- Suggested fix

## Review Target: $ARGUMENTS
