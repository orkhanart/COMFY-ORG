# Rules and Guardrails for AI-Assisted Development

Structured rules to prevent hallucinations, security vulnerabilities, and bad code.

## Rule Categories

### MUST Rules (Non-negotiable)
- Rules that MUST always be followed
- Violations are blocking issues

### SHOULD Rules (Strong recommendations)
- Rules that SHOULD be followed in most cases
- Exceptions require justification

### MAY Rules (Guidelines)
- Rules that MAY be followed based on context
- Flexibility allowed

---

## Code Quality Rules

### MUST: No `any` Types (New Code Policy)

**Policy**: Strict for NEW code, existing violations grandfathered.

```typescript
// BAD - Never write new code like this
const data: any = fetchData()
function process(input: any): any

// GOOD - All new code must be typed
const data: UserData = fetchData()
function process(input: ProcessInput): ProcessOutput

// For dynamic data, use unknown + type guards
const data: unknown = await fetchData()
if (isUserData(data)) {
  // data is now typed as UserData
}
```

**Current Baseline (ComfyUI Frontend)**:
- 309 existing `any` violations (grandfathered)
- Categories: third-party libs, API responses, legacy litegraph

### Grandfathered Exceptions (Do Not Add More)

These areas have existing `any` usage that is tolerated but should not be expanded:

| Location | Reason | Future Direction |
|----------|--------|------------------|
| `src/lib/litegraph/` | Legacy third-party library | Isolate with typed wrappers |
| `src/types/litegraph-augmentation.d.ts` | Library type definitions | Improve incrementally |
| `src/scripts/api.ts` | Backend API responses | Add Zod schemas for new endpoints |
| `src/types/extensionTypes.ts` | PrimeVue integration | Create typed component wrappers |

### MUST: No Type Assertions to `any` (New Code)

```typescript
// BAD - Never write this in new code
const result = someValue as any

// GOOD - Use specific types or unknown
const result = someValue as SpecificType

// Or use type guards for runtime checking
function isValidResult(val: unknown): val is Result {
  return typeof val === 'object' && val !== null && 'id' in val
}
```

### MUST: Verify Package Imports
Before using any import, verify the package:
1. Exists in package.json or pnpm-workspace.yaml
2. Is a real npm package (check npmjs.com)
3. Has correct import path

```typescript
// VERIFY: Does this package exist?
import { something } from 'possibly-hallucinated-package'
```

### SHOULD: Follow Existing Patterns
```typescript
// Look at existing code first
// If components use Composition API, use Composition API
// If stores use Pinia, use Pinia
// Don't introduce new patterns without discussion
```

### SHOULD: Minimal Changes
```typescript
// BAD: Refactoring unrelated code
// "While I'm here, let me also clean up..."

// GOOD: Only change what's needed
// Focus on the task at hand
```

---

## Security Rules

### MUST: No Command Injection
```typescript
// BAD
exec(`rm -rf ${userInput}`)

// GOOD
exec('rm', ['-rf', sanitizedPath])
```

### MUST: No XSS Vulnerabilities
```vue
<!-- BAD -->
<div v-html="userContent"></div>

<!-- GOOD -->
<div>{{ sanitizedContent }}</div>
<!-- Or use DOMPurify -->
<div v-html="DOMPurify.sanitize(userContent)"></div>
```

### MUST: No Hardcoded Secrets
```typescript
// BAD
const apiKey = 'sk-1234567890'

// GOOD
const apiKey = process.env.API_KEY
```

### SHOULD: Validate External Input
```typescript
// Always validate data from:
// - User input
// - API responses
// - URL parameters
// - File uploads
```

---

## Vue/Frontend Specific Rules

### MUST: Use `cn()` for Class Merging
```vue
<!-- BAD -->
<div :class="['base-class', condition && 'conditional-class']"></div>

<!-- GOOD -->
<script setup>
import { cn } from '@/utils/tailwindUtil'
</script>
<div :class="cn('base-class', condition && 'conditional-class')"></div>
```

### MUST: No Dark Mode Tailwind Variants
```vue
<!-- BAD -->
<div class="bg-white dark:bg-gray-900"></div>

<!-- GOOD: Use semantic theme values -->
<div class="bg-surface"></div>
```

### SHOULD: Composition API with `<script setup>`
```vue
<!-- Preferred pattern -->
<script setup lang="ts">
import { ref, computed } from 'vue'

const count = ref(0)
const doubled = computed(() => count.value * 2)
</script>
```

### SHOULD: Props and Emits Definitions
```vue
<script setup lang="ts">
// Define props with types
const props = defineProps<{
  title: string
  count?: number
}>()

// Define emits with types
const emit = defineEmits<{
  (e: 'update', value: number): void
  (e: 'close'): void
}>()
</script>
```

---

## Testing Rules

### MUST: Don't Delete Tests to Pass
```typescript
// BAD: Deleting or commenting out failing tests
// it.skip('should work', ...)
// // it('should work', ...)

// GOOD: Fix the code or update the test properly
```

### MUST: Don't Circumvent Quality Checks
```bash
# BAD
git commit --no-verify
pnpm test -- --passWithNoTests

# GOOD
# Fix the issues, then commit
```

### SHOULD: Run Tests After Changes
```bash
# After every code change
pnpm typecheck
pnpm lint
pnpm test:unit -- affected/test.test.ts
```

### SHOULD: Write Tests for New Features
```typescript
// New feature = new tests
// At minimum: happy path + error cases
```

---

## Git Rules

### MUST: No AI Mentions in Commits
```bash
# BAD
git commit -m "Fixed bug (Claude helped)"
git commit -m "AI-generated code for feature X"

# GOOD
git commit -m "[bugfix] Fix null pointer in user auth"
```

### SHOULD: Use Conventional Commits
```bash
# Format: [type] Description
[feat] Add user authentication
[bugfix] Fix memory leak in graph renderer
[docs] Update API documentation
[refactor] Simplify state management
```

### SHOULD: Atomic Commits
```bash
# One logical change per commit
# Not: "Fixed everything"
```

---

## Session Management Rules

### SHOULD: Clear Context Between Tasks
```
# After completing a feature or fixing a bug
/clear
# Start fresh for the next task
```

### SHOULD: Verify Before Large Operations
```
# Before bulk changes
"Show me the plan first, don't make changes yet"

# Before refactoring
"Read the files and explain what you'll change"
```

### MAY: Use Checkpoints
```bash
# Before risky operations
git stash
# Or create a branch
git checkout -b experiment/feature-name
```

---

## Prompt Engineering Rules

### SHOULD: Be Specific
```
# BAD
"Fix the bug"

# GOOD
"Fix the null pointer exception in src/stores/userStore.ts
when user.preferences is undefined. The error occurs on line 45."
```

### SHOULD: Provide Context
```
# BAD
"Add a button"

# GOOD
"Add a 'Save' button to the SettingsPanel component.
It should:
- Use PrimeVue Button component
- Call settingsStore.save() on click
- Show loading state while saving
- Match existing button styles in the panel"
```

### SHOULD: Constrain the Solution
```
# BAD
"Make it work"

# GOOD
"Implement using Vue 3 Composition API,
TypeScript strict mode, no any types,
follow the pattern in ExistingComponent.vue"
```

---

## Enforcement

### Automated Checks
- TypeScript strict mode (`pnpm typecheck`)
- ESLint rules (`pnpm lint`)
- Pre-commit hooks (husky)
- CI/CD pipeline

### Manual Review
- Code review before merge
- Diff review for AI changes
- Security review for sensitive code

### Monitoring
- Track hallucination patterns
- Document edge cases
- Update rules based on learnings
