# Component Creation Command

Create a new Vue component following project conventions.

## Component Requirements

### File Structure
```
src/components/[category]/
├── MyComponent.vue
├── MyComponent.test.ts (if complex logic)
└── README.md (if part of a feature group)
```

### Component Template

```vue
<script setup lang="ts">
import { ref, computed } from 'vue'
import { cn } from '@/utils/tailwindUtil'

// Props
const props = defineProps<{
  // Required props
  title: string
  // Optional props with defaults
  variant?: 'primary' | 'secondary'
}>()

// Emits
const emit = defineEmits<{
  (e: 'update', value: string): void
  (e: 'close'): void
}>()

// State
const isActive = ref(false)

// Computed
const displayTitle = computed(() => props.title.toUpperCase())

// Methods
function handleClick() {
  emit('update', 'clicked')
}
</script>

<template>
  <div :class="cn('base-styles', props.variant === 'primary' && 'primary-styles')">
    <h2>{{ displayTitle }}</h2>
    <button @click="handleClick">
      Action
    </button>
  </div>
</template>
```

## Conventions

### Naming
- PascalCase for component files: `MyComponent.vue`
- Props should be typed inline with `defineProps<>()`
- Emits should be typed inline with `defineEmits<>()`

### Styling
- Use semantic theme colors (not `dark:` variants)
- Use `cn()` for conditional classes
- Prefer Tailwind over custom CSS

### State Management
- Component state: `ref()` / `reactive()`
- Shared state: Pinia stores
- Cross-component logic: Composables

## Quality Checklist
- [ ] Props are properly typed
- [ ] Emits are properly typed
- [ ] No `any` types
- [ ] Using `cn()` for class merging
- [ ] Semantic color classes
- [ ] Follows existing patterns

## Component Name: $ARGUMENTS
