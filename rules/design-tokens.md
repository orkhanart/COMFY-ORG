# ComfyUI Design Tokens Reference

> Source: `ComfyUI_frontend/packages/design-system/src/css/style.css`

## Semantic Color Tokens

### Backgrounds

| Token | Light Mode | Dark Mode | Usage |
|-------|------------|-----------|-------|
| `bg-base-background` | white | charcoal-800 | Main app background |
| `bg-secondary-background` | smoke-200 | charcoal-600 | Secondary surfaces, cards |
| `bg-secondary-background-hover` | smoke-200 | charcoal-400 | Hover state for secondary |
| `bg-secondary-background-selected` | smoke-600 | charcoal-200 | Selected state |
| `bg-primary-background` | azure-400 | azure-600 | Primary actions, buttons |
| `bg-primary-background-hover` | cobalt-800 | azure-400 | Primary hover |
| `bg-destructive-background` | coral-500 | coral-700 | Destructive actions |
| `bg-destructive-background-hover` | coral-600 | coral-600 | Destructive hover |
| `bg-warning-background` | gold-400 | gold-600 | Warning states |
| `bg-warning-background-hover` | gold-500 | gold-500 | Warning hover |

### Interface

| Token | Light Mode | Dark Mode | Usage |
|-------|------------|-----------|-------|
| `bg-interface-panel-surface` | white | charcoal-800 | Panel backgrounds |
| `bg-interface-menu-component-surface-hovered` | smoke-200 | charcoal-400 | Menu hover |
| `bg-interface-menu-component-surface-selected` | smoke-400 | charcoal-300 | Menu selected |
| `bg-nav-background` | white | charcoal-800 | Navigation background |

### Node Components

| Token | Light Mode | Dark Mode | Usage |
|-------|------------|-----------|-------|
| `bg-node-component-surface` | white | charcoal-600 | Node surface |
| `bg-node-component-surface-hovered` | smoke-200 | charcoal-600 | Node hover |
| `bg-node-component-header-surface` | white | charcoal-800 | Node header |
| `bg-component-node-background` | white | charcoal-600 | Node background |
| `bg-component-node-widget-background` | secondary-background | secondary-background-hover | Widget bg |
| `bg-component-node-widget-background-hovered` | secondary-background-hover | secondary-background-selected | Widget hover |
| `text-component-node-foreground` | base-foreground | base-foreground | Node text |
| `border-component-node-border` | border-default | charcoal-100 | Node border |

### Modal

| Token | Light Mode | Dark Mode | Usage |
|-------|------------|-----------|-------|
| `bg-modal-card-background` | secondary-background | secondary-background | Modal cards |
| `bg-modal-card-background-hovered` | secondary-background-hover | secondary-background-hover | Modal card hover |
| `bg-modal-panel-background` | white | charcoal-600 | Modal panel |
| `bg-modal-card-tag-background` | smoke-400 | ash-800 | Tags in modals |
| `text-modal-card-tag-foreground` | base-foreground | base-foreground | Tag text |
| `border-modal-card-border-highlighted` | secondary-background-selected | ash-400 | Highlighted card border |

### Buttons

| Token | Light Mode | Dark Mode | Usage |
|-------|------------|-----------|-------|
| `bg-button-surface` | white | charcoal-600 | Button background |
| `bg-button-hover-surface` | smoke-200 | charcoal-600 | Button hover |
| `bg-button-active-surface` | smoke-400 | charcoal-600 | Button active |

---

## Text Colors

| Token | Light Mode | Dark Mode | Usage |
|-------|------------|-----------|-------|
| `text-base-foreground` | charcoal-800 | white | Primary text |
| `text-muted-foreground` | charcoal-200 | smoke-800 | Secondary/muted text |
| `text-primary` | charcoal-700 | white | Alternative primary |
| `text-secondary` | ash-500 | slate-100 | Tertiary text |

---

## Border Colors

| Token | Light Mode | Dark Mode | Usage |
|-------|------------|-----------|-------|
| `border-border-default` | smoke-600 | charcoal-200 | Standard borders |
| `border-border-subtle` | smoke-400 | charcoal-300 | Subtle borders |
| `border-interface-stroke` | smoke-300 | charcoal-400 | Interface strokes |
| `border-node-stroke` | smoke-400 | ash-800 | Node borders |

---

## Brand Colors

| Token | Value | Usage |
|-------|-------|-------|
| `bg-brand-yellow` | electric-400 (#f0ff41) | ComfyUI brand yellow |
| `bg-brand-blue` | sapphire-700 (#172dd7) | ComfyUI brand blue |

---

## Palette Colors (Raw)

> Use semantic tokens above when possible. Raw palette for reference only.

### Charcoal (Dark grays)
| Token | Hex |
|-------|-----|
| `charcoal-100` | #55565e |
| `charcoal-200` | #494a50 |
| `charcoal-300` | #3c3d42 |
| `charcoal-400` | #313235 |
| `charcoal-500` | #2d2e32 |
| `charcoal-600` | #262729 |
| `charcoal-700` | #202121 |
| `charcoal-800` | #171718 |

### Smoke (Light grays)
| Token | Hex |
|-------|-----|
| `smoke-100` | #f3f3f3 |
| `smoke-200` | #e9e9e9 |
| `smoke-300` | #e1e1e1 |
| `smoke-400` | #d9d9d9 |
| `smoke-500` | #c5c5c5 |
| `smoke-600` | #b4b4b4 |
| `smoke-700` | #a0a0a0 |
| `smoke-800` | #8a8a8a |

### Azure (Blues)
| Token | Hex |
|-------|-----|
| `azure-300` | #78bae9 |
| `azure-400` | #31b9f4 |
| `azure-600` | #0b8ce9 |

### Coral (Reds)
| Token | Hex |
|-------|-----|
| `coral-500` | #f75951 |
| `coral-600` | #e04e48 |
| `coral-700` | #b33a3a |

### Gold (Yellows)
| Token | Hex |
|-------|-----|
| `gold-400` | #fcbf64 |
| `gold-500` | #fdab34 |
| `gold-600` | #fd9903 |

### Jade (Greens)
| Token | Hex |
|-------|-----|
| `jade-400` | #47e469 |
| `jade-600` | #00cd72 |
