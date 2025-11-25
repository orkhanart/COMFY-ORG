# ComfyUI Component Patterns

> Vue 3 component patterns for ComfyUI frontend

## File Structure

```vue
<template>
  <!-- Template first -->
</template>

<script setup lang="ts">
// 1. Vue imports
import { computed, ref } from 'vue'

// 2. External imports
import Button from 'primevue/button'

// 3. Internal imports
import { cn } from '@/utils/tailwindUtil'

// 4. Types
interface Props {
  variant?: 'default' | 'accent'
  size?: 'sm' | 'md' | 'lg'
  disabled?: boolean
  class?: string
}

// 5. Props with defaults (Vue 3.5 destructuring)
const {
  variant = 'default',
  size = 'md',
  disabled = false,
  class: className
} = defineProps<Props>()

// 6. Emits
const emit = defineEmits<{
  click: [event: MouseEvent]
  change: [value: string]
}>()

// 7. Composables
const { t } = useI18n()

// 8. Reactive state
const isOpen = ref(false)

// 9. Computed
const containerClass = computed(() =>
  cn(
    'base-styles',
    variant === 'accent' && 'accent-styles',
    className
  )
)

// 10. Methods
function handleClick(event: MouseEvent) {
  if (!disabled) {
    emit('click', event)
  }
}
</script>
```

---

## Class Merging

Always use `cn()` utility:

```typescript
import { cn } from '@/utils/tailwindUtil'

// In computed
const classes = computed(() =>
  cn(
    'base-class another-base',
    condition && 'conditional-class',
    props.class
  )
)

// In template
<div :class="cn('inline-class', isActive && 'active-class')" />
```

**Never use:**
```vue
<!-- DON'T DO THIS -->
<div :class="['class1', condition ? 'class2' : '']" />
```

---

## PrimeVue Components

### Unstyled Pattern
```vue
<Button
  unstyled
  :class="buttonClasses"
  @click="handleClick"
>
  <slot />
</Button>
```

### Deprecated Replacements

> **Note:** Migration in progress. Some files still use deprecated components.
> New code should always use the replacements below.

| Deprecated | Use Instead |
|------------|-------------|
| Dropdown | Select |
| OverlayPanel | Popover |
| Calendar | DatePicker |
| InputSwitch | ToggleSwitch |
| Sidebar | Drawer |
| Chips | AutoComplete (multiple) |
| TabMenu | Tabs |
| Steps | Stepper |
| InlineMessage | Message |

---

## Composables

### Prefer VueUse

```typescript
// Instead of manual event listeners
import { useElementHover } from '@vueuse/core'
const isHovered = useElementHover(elementRef)

// Instead of manual intersection observer
import { useIntersectionObserver } from '@vueuse/core'
useIntersectionObserver(target, ([{ isIntersecting }]) => {
  // handle visibility
})

// Instead of manual event listeners
import { useEventListener } from '@vueuse/core'
useEventListener(window, 'resize', handler)
```

---

## i18n Strings

```typescript
import { useI18n } from 'vue-i18n'

const { t } = useI18n()

// In template
<span>{{ t('component.label') }}</span>

// With interpolation
<span>{{ t('component.count', { count: items.length }) }}</span>
```

Strings location: `src/locales/en/main.json`

---

## Props Patterns

### With Defaults
```typescript
const {
  size = 'md',
  variant = 'default',
  disabled = false
} = defineProps<Props>()
```

### Boolean Props
```typescript
interface Props {
  disabled?: boolean
  loading?: boolean
}

// Usage: <MyComponent disabled loading />
```

### Class Prop
```typescript
interface Props {
  class?: string  // or HTMLAttributes['class']
}

// Always merge with cn()
const classes = computed(() => cn('base', props.class))
```

---

## Emit Patterns

### Typed Emits
```typescript
const emit = defineEmits<{
  click: [event: MouseEvent]
  'update:modelValue': [value: string]
  change: [newValue: string, oldValue: string]
}>()
```

### v-model Support
```typescript
interface Props {
  modelValue?: string
}

const emit = defineEmits<{
  'update:modelValue': [value: string]
}>()

// In handler
function updateValue(newValue: string) {
  emit('update:modelValue', newValue)
}
```

---

## Slots

### Default Slot
```vue
<template>
  <div class="wrapper">
    <slot />
  </div>
</template>
```

### Named Slots
```vue
<template>
  <div class="card">
    <header v-if="$slots.header">
      <slot name="header" />
    </header>
    <main>
      <slot />
    </main>
    <footer v-if="$slots.footer">
      <slot name="footer" />
    </footer>
  </div>
</template>
```

### Scoped Slots
```vue
<template>
  <ul>
    <li v-for="item in items" :key="item.id">
      <slot name="item" :item="item" :index="index">
        {{ item.name }}
      </slot>
    </li>
  </ul>
</template>
```

---

## Icons

```vue
<!-- Lucide icons -->
<span class="icon-[lucide--plus] size-4 text-base-foreground" />
<span class="icon-[lucide--x] size-4" />
<span class="icon-[lucide--check] size-4" />

<!-- ComfyUI custom icons -->
<span class="icon-[comfy--workflow] size-5" />
<span class="icon-[comfy--node] size-5" />
```

---

## Theming

**IMPORTANT:** Never use `dark:` or `dark-theme:` Tailwind variants. Use semantic color tokens that automatically adapt to the current theme:

```vue
<!-- CORRECT: Semantic tokens adapt automatically -->
<div class="bg-secondary-background">
  <span class="text-base-foreground">Content</span>
</div>

<!-- WRONG: Never use theme variants -->
<div class="bg-white dark-theme:bg-charcoal-600">
  <span class="text-black dark-theme:text-white">Content</span>
</div>
```

See `design-tokens.md` for available semantic tokens.
