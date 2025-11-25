# CLAUDE.md Template Guide

This guide explains how to create effective CLAUDE.md files that prevent AI hallucinations and ensure consistent code quality.

## File Hierarchy

Claude reads CLAUDE.md files in this order (later overrides earlier):

```
~/.claude/CLAUDE.md          # Personal global preferences
./CLAUDE.md                  # Project root (team-shared)
./CLAUDE.local.md            # Personal project prefs (gitignored)
./src/CLAUDE.md              # Subdirectory-specific context
./src/components/CLAUDE.md   # More specific context
```

## Best Practices

### Keep It Concise
- **100-200 lines maximum** for root CLAUDE.md
- Move details to per-folder CLAUDE.md files
- Human-readable, not exhaustive

### What to Include
1. Build commands
2. Test commands
3. Code style guidelines
4. Architecture overview
5. Common pitfalls
6. File naming conventions

### What NOT to Include
- Entire codebase documentation
- Every function signature
- Redundant information from code comments

## Template: Project Root CLAUDE.md

```markdown
# Project Name

## Quick Commands

- `pnpm dev`: Start development server
- `pnpm build`: Build for production
- `pnpm test:unit`: Run unit tests
- `pnpm typecheck`: Type checking
- `pnpm lint`: Linting
- `pnpm format`: Format code

## Architecture

Brief description of project structure:
- `src/components/` - Vue components
- `src/stores/` - Pinia stores
- `src/composables/` - Vue composables
- `src/services/` - API services

## Code Style

- Vue 3 Composition API with `<script setup>`
- TypeScript strict mode, NO `any` types
- Use `cn()` from `@/utils/tailwindUtil` for class merging
- Follow existing patterns in codebase

## Common Pitfalls

- NEVER use `any` type
- NEVER use `:class="[]"` - use `cn()` instead
- NEVER use `dark:` tailwind variants - use semantic theme values
- Always run typecheck after changes

## Testing

- Run single test: `pnpm test:unit -- path/to/test.test.ts`
- Prefer single tests over full suite for speed
- Check existing tests for patterns

## Workflow

1. Read existing code before modifying
2. Run typecheck after code changes
3. Run tests before committing
4. Use descriptive commit messages
```

## Template: Component Subdirectory CLAUDE.md

```markdown
# Components Directory

## Structure

- `common/` - Shared UI components
- `dialog/` - Modal dialogs
- `graph/` - Graph canvas components
- `sidebar/` - Sidebar panels

## Patterns

### Component File Structure
```vue
<script setup lang="ts">
// Imports
// Props/Emits definitions
// Composables
// Reactive state
// Computed properties
// Methods
// Lifecycle hooks
</script>

<template>
  <!-- Template -->
</template>
```

### Naming Conventions
- PascalCase for component files: `MyComponent.vue`
- camelCase for composables: `useMyHook.ts`
- kebab-case for CSS classes

### State Management
- Use Pinia stores for global state
- Use composables for shared logic
- Use local refs for component state
```

## Template: Personal Global (~/.claude/CLAUDE.md)

```markdown
# Personal Preferences

## Communication Style
- Be concise and direct
- Show code diffs clearly
- Explain non-obvious decisions

## Workflow Preferences
- Always run tests after changes
- Commit frequently with clear messages
- Ask before making large changes

## Tools
- Prefer pnpm over npm
- Use Vitest for testing
- Use Prettier for formatting
```

## Using Imports

CLAUDE.md can reference other files:

```markdown
# Project Guide

@docs/ARCHITECTURE.md
@docs/CONVENTIONS.md

## Additional Context
...
```

## Evolving Your CLAUDE.md

Signs it needs updating:
- You repeat the same instructions across sessions
- AI keeps making the same mistakes
- New patterns emerge in the codebase
- Team conventions change

## Validation

Test your CLAUDE.md by:
1. Starting a fresh session
2. Asking AI to explain project conventions
3. Checking if responses match your expectations
4. Refining based on gaps

## Anti-Patterns

### Too Long
```markdown
# BAD: 500+ lines of documentation
Every function, every type, every edge case...
```

### Too Vague
```markdown
# BAD: No actionable guidance
This is a Vue project. Use TypeScript.
```

### Contradictory
```markdown
# BAD: Conflicting instructions
Use any for flexibility.
Never use any types.
```

## ComfyUI Frontend Specific

For this project, the CLAUDE.md should emphasize:
- Vue 3 Composition API patterns
- PrimeVue component library usage
- Pinia store conventions
- LiteGraph integration patterns
- Extension system architecture
