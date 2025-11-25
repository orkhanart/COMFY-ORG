# UI Component Patterns

> Quick reference patterns for common ComfyUI components

## Buttons

### Icon Button
```vue
<IconButton type="secondary" size="md" @click="handler">
  <span class="icon-[lucide--plus]" />
</IconButton>
```

### Text Button
```vue
<TextButton
  label="Submit"
  type="primary"
  size="md"
  @click="handler"
/>
```

### Icon + Text Button
```vue
<IconTextButton
  label="Add Item"
  type="secondary"
  size="md"
  @click="handler"
>
  <template #icon>
    <span class="icon-[lucide--plus]" />
  </template>
</IconTextButton>
```

### Button Types
| Type | Light Mode | Dark Mode | Usage |
|------|------------|-----------|-------|
| primary | `bg-neutral-900 text-white` | `bg-white text-neutral-900` | Primary actions |
| secondary | `bg-secondary-background text-base-foreground` | Same (semantic) | Default actions |
| transparent | `bg-transparent text-base-foreground` | Same (semantic) | Subtle actions |
| accent | `bg-primary-background text-white font-bold` | Same (semantic) | Highlighted actions |

### Button Sizes
| Size | Icon Button | Text Button |
|------|-------------|-------------|
| sm | size-8 | px-2 py-1.5 text-xs |
| md | size-10 | px-2.5 py-2 text-sm |

---

## Cards

### Basic Card
```vue
<div class="bg-secondary-background rounded-lg p-4">
  <!-- content -->
</div>
```

### Hoverable Card
```vue
<div class="bg-secondary-background hover:bg-secondary-background-hover rounded-lg p-4 transition-colors cursor-pointer">
  <!-- content -->
</div>
```

### Modal Card
```vue
<div class="bg-modal-card-background hover:bg-modal-card-background-hovered rounded-lg p-4 border border-transparent hover:border-modal-card-border-highlighted">
  <!-- content -->
</div>
```

---

## Panels

### Side Panel
```vue
<div class="bg-interface-panel-surface border-r border-interface-stroke h-full">
  <!-- panel content -->
</div>
```

### Floating Panel
```vue
<div class="bg-interface-panel-surface border border-interface-stroke rounded-lg shadow-interface">
  <!-- floating content -->
</div>
```

---

## Inputs

### Text Input
```vue
<div class="bg-secondary-background rounded-lg">
  <input
    class="w-full bg-transparent px-3 py-2 text-sm text-base-foreground placeholder:text-muted-foreground outline-none"
    placeholder="Enter text..."
  />
</div>
```

### Search Input
```vue
<div class="flex items-center gap-2 bg-secondary-background rounded-lg px-3 py-2">
  <span class="icon-[lucide--search] size-4 text-muted-foreground" />
  <input
    class="flex-1 bg-transparent text-sm text-base-foreground placeholder:text-muted-foreground outline-none"
    placeholder="Search..."
  />
</div>
```

---

## Lists

### Simple List
```vue
<ul class="flex flex-col gap-1">
  <li
    v-for="item in items"
    :key="item.id"
    class="px-3 py-2 rounded-lg hover:bg-secondary-background-hover cursor-pointer"
  >
    {{ item.name }}
  </li>
</ul>
```

### Selectable List
```vue
<ul class="flex flex-col gap-1">
  <li
    v-for="item in items"
    :key="item.id"
    :class="cn(
      'px-3 py-2 rounded-lg cursor-pointer transition-colors',
      selected === item.id
        ? 'bg-secondary-background-selected'
        : 'hover:bg-secondary-background-hover'
    )"
    @click="selected = item.id"
  >
    {{ item.name }}
  </li>
</ul>
```

---

## Navigation

### Nav Item
```vue
<button
  :class="cn(
    'flex items-center gap-2 px-3 py-2 rounded-lg w-full text-left transition-colors',
    isActive
      ? 'bg-interface-menu-component-surface-selected text-base-foreground'
      : 'text-muted-foreground hover:bg-interface-menu-component-surface-hovered hover:text-base-foreground'
  )"
>
  <span :class="cn('size-5', icon)" />
  <span class="text-sm">{{ label }}</span>
</button>
```

---

## Tags/Chips

### Basic Tag
```vue
<span class="inline-flex items-center px-2 py-1 text-xs rounded-md bg-modal-card-tag-background text-modal-card-tag-foreground">
  {{ label }}
</span>
```

### Removable Tag
```vue
<span class="inline-flex items-center gap-1 px-2 py-1 text-xs rounded-md bg-modal-card-tag-background text-modal-card-tag-foreground">
  {{ label }}
  <button class="hover:text-base-foreground" @click="remove">
    <span class="icon-[lucide--x] size-3" />
  </button>
</span>
```

---

## Loading States

### Skeleton
```vue
<div class="animate-pulse bg-secondary-background rounded-lg h-4 w-full" />
```

### Spinner
```vue
<span class="icon-[lucide--loader-2] size-5 animate-spin text-muted-foreground" />
```

---

## Empty States

```vue
<div class="flex flex-col items-center justify-center py-12 text-center">
  <span class="icon-[lucide--inbox] size-12 text-muted-foreground mb-4" />
  <p class="text-sm text-muted-foreground">No items found</p>
</div>
```

---

## Dividers

### Horizontal
```vue
<hr class="border-border-subtle" />
```

### With Text
```vue
<div class="flex items-center gap-4">
  <hr class="flex-1 border-border-subtle" />
  <span class="text-xs text-muted-foreground">OR</span>
  <hr class="flex-1 border-border-subtle" />
</div>
```
