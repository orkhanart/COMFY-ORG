# Spacing & Typography Reference

> Standard spacing and typography scales for ComfyUI

## Spacing Scale

### Tailwind Spacing Values

| Class | rem | px | Usage |
|-------|-----|-----|-------|
| 0 | 0 | 0 | None |
| px | 1px | 1 | Hairline |
| 0.5 | 0.125rem | 2 | Micro |
| 1 | 0.25rem | 4 | Tight |
| 1.5 | 0.375rem | 6 | Small |
| 2 | 0.5rem | 8 | Default gap |
| 2.5 | 0.625rem | 10 | Medium-small |
| 3 | 0.75rem | 12 | Medium |
| 3.5 | 0.875rem | 14 | Medium-large |
| 4 | 1rem | 16 | Standard |
| 5 | 1.25rem | 20 | Large |
| 6 | 1.5rem | 24 | Section |
| 7 | 1.75rem | 28 | Large gap |
| 8 | 2rem | 32 | XL |
| 9 | 2.25rem | 36 | XXL |
| 10 | 2.5rem | 40 | XXXL |
| 12 | 3rem | 48 | Huge |
| 14 | 3.5rem | 56 | Massive |
| 16 | 4rem | 64 | Maximum |

### Common Spacing Patterns

| Use Case | Padding | Gap |
|----------|---------|-----|
| Button (sm) | px-2 py-1.5 | - |
| Button (md) | px-2.5 py-2 | - |
| Card | p-4 | - |
| Panel | p-4 | gap-3 |
| Modal | p-6 | gap-4 |
| List items | py-2 | gap-2 |
| Form fields | - | gap-2 |
| Section | py-6 | gap-6 |

---

## Typography

### Font Sizes

| Class | Size | Line Height | Usage |
|-------|------|-------------|-------|
| text-xxxs | 0.5625rem (9px) | 1.78 | Micro labels |
| text-xxs | 0.625rem (10px) | 1.6 | Captions |
| text-xs | 0.75rem (12px) | 1.33 | Small text |
| text-sm | 0.875rem (14px) | 1.43 | Body text |
| text-base | 1rem (16px) | 1.5 | Default |
| text-lg | 1.125rem (18px) | 1.56 | Large body |
| text-xl | 1.25rem (20px) | 1.4 | Headings |
| text-2xl | 1.5rem (24px) | 1.33 | Large headings |

### Font Weights

| Class | Weight | Usage |
|-------|--------|-------|
| font-normal | 400 | Body text |
| font-medium | 500 | Emphasis |
| font-semibold | 600 | Strong emphasis |
| font-bold | 700 | Headings, labels |

### Font Family

| Class | Family |
|-------|--------|
| font-inter | Inter, sans-serif |

---

## Typography Patterns

### Headings

```html
<!-- Page title -->
<h1 class="text-xl font-bold text-base-foreground">Page Title</h1>

<!-- Section title -->
<h2 class="text-lg font-bold text-base-foreground">Section</h2>

<!-- Subsection -->
<h3 class="text-base font-semibold text-base-foreground">Subsection</h3>
```

### Body Text

```html
<!-- Primary body -->
<p class="text-sm text-base-foreground">Main content text</p>

<!-- Secondary/muted -->
<p class="text-sm text-muted-foreground">Secondary information</p>

<!-- Small/caption -->
<span class="text-xs text-muted-foreground">Caption or hint</span>
```

### Labels

```html
<!-- Form label -->
<label class="text-sm font-medium text-base-foreground">Label</label>

<!-- Small label -->
<span class="text-xs font-medium text-muted-foreground">LABEL</span>
```

---

## Sizing

### Fixed Sizes

| Class | Size | Usage |
|-------|------|-------|
| size-4 | 16px | Small icons |
| size-5 | 20px | Default icons |
| size-6 | 24px | Large icons |
| size-8 | 32px | Icon buttons (sm) |
| size-10 | 40px | Icon buttons (md) |
| size-12 | 48px | Large buttons |

### Width Constraints

| Class | Value | Usage |
|-------|-------|-------|
| w-full | 100% | Full width |
| max-w-xs | 20rem | Small containers |
| max-w-sm | 24rem | Cards |
| max-w-md | 28rem | Modals (sm) |
| max-w-lg | 32rem | Modals (md) |
| max-w-xl | 36rem | Modals (lg) |

---

## Corner Radius

| Class | Radius | Usage |
|-------|--------|-------|
| rounded-none | 0 | Sharp |
| rounded-sm | 0.125rem | Subtle |
| rounded | 0.25rem | Default |
| rounded-md | 0.375rem | Medium |
| rounded-lg | 0.5rem | Cards, buttons |
| rounded-xl | 0.75rem | Large cards |
| rounded-2xl | 1rem | Modals |
| rounded-full | 9999px | Pills, avatars |

---

## Common Layout Patterns

### Flex Row
```html
<div class="flex items-center gap-2">
  <!-- children -->
</div>
```

### Flex Column
```html
<div class="flex flex-col gap-3">
  <!-- children -->
</div>
```

### Centered Content
```html
<div class="flex items-center justify-center">
  <!-- centered child -->
</div>
```

### Space Between
```html
<div class="flex items-center justify-between">
  <span>Left</span>
  <span>Right</span>
</div>
```

### Grid
```html
<div class="grid grid-cols-2 gap-4">
  <!-- grid items -->
</div>
```
