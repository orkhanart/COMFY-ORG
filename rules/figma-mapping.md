# Figma to Code Mapping

> Reference for translating Figma designs to ComfyUI code

## Color Token Mapping

### Backgrounds

| Figma Token | CSS Variable | Tailwind Class |
|-------------|--------------|----------------|
| Colors/Surface/Primary | --base-background | bg-base-background |
| Colors/Surface/Secondary | --secondary-background | bg-secondary-background |
| Colors/Surface/Hover | --secondary-background-hover | bg-secondary-background-hover |
| Colors/Surface/Selected | --secondary-background-selected | bg-secondary-background-selected |
| Colors/Surface/Accent | --primary-background | bg-primary-background |
| Colors/Surface/Destructive | --destructive-background | bg-destructive-background |
| Colors/Surface/Warning | --warning-background | bg-warning-background |
| Colors/Surface/Panel | --interface-panel-surface | bg-interface-panel-surface |
| Colors/Surface/Modal | --modal-panel-background | bg-modal-panel-background |

### Text

| Figma Token | CSS Variable | Tailwind Class |
|-------------|--------------|----------------|
| Colors/Text/Primary | --base-foreground | text-base-foreground |
| Colors/Text/Secondary | --muted-foreground | text-muted-foreground |
| Colors/Text/Tertiary | --text-secondary | text-secondary |

### Borders

| Figma Token | CSS Variable | Tailwind Class |
|-------------|--------------|----------------|
| Colors/Border/Default | --border-default | border-border-default |
| Colors/Border/Subtle | --border-subtle | border-border-subtle |
| Colors/Border/Stroke | --interface-stroke | border-interface-stroke |

---

## Spacing Scale

| Figma (px) | Tailwind | rem | Usage |
|------------|----------|-----|-------|
| 0 | 0 | 0 | None |
| 2 | 0.5 | 0.125rem | Micro spacing |
| 4 | 1 | 0.25rem | Tight spacing |
| 6 | 1.5 | 0.375rem | Small gap |
| 8 | 2 | 0.5rem | Default gap |
| 10 | 2.5 | 0.625rem | Medium-small |
| 12 | 3 | 0.75rem | Medium |
| 14 | 3.5 | 0.875rem | Medium-large |
| 16 | 4 | 1rem | Standard |
| 20 | 5 | 1.25rem | Large |
| 24 | 6 | 1.5rem | Section gap |
| 28 | 7 | 1.75rem | Large gap |
| 32 | 8 | 2rem | Extra large |
| 40 | 10 | 2.5rem | XXL |
| 48 | 12 | 3rem | XXXL |
| 64 | 16 | 4rem | Huge |

---

## Typography

### Font Family
| Figma | Tailwind |
|-------|----------|
| Inter | font-inter |

### Font Sizes

| Figma Style | Tailwind | Size |
|-------------|----------|------|
| Heading/2XL | text-2xl | 1.5rem |
| Heading/XL | text-xl | 1.25rem |
| Heading/L | text-lg | 1.125rem |
| Heading/M | text-base | 1rem |
| Body/L | text-base | 1rem |
| Body/M | text-sm | 0.875rem |
| Body/S | text-xs | 0.75rem |
| Caption/M | text-xxs | 0.625rem |
| Caption/S | text-xxxs | 0.5625rem |

### Font Weights

| Figma | Tailwind |
|-------|----------|
| Regular | font-normal |
| Medium | font-medium |
| Semibold | font-semibold |
| Bold | font-bold |

---

## Corner Radius

| Figma (px) | Tailwind | Usage |
|------------|----------|-------|
| 0 | rounded-none | Sharp corners |
| 2 | rounded-sm | Subtle rounding |
| 4 | rounded | Default small |
| 6 | rounded-md | Medium |
| 8 | rounded-lg | Cards, buttons |
| 12 | rounded-xl | Large cards |
| 16 | rounded-2xl | Modal corners |
| 9999 | rounded-full | Pills, avatars |

---

## Shadows

| Figma | Tailwind | Usage |
|-------|----------|-------|
| Elevation/None | shadow-none | No shadow |
| Elevation/SM | shadow-sm | Subtle elevation |
| Elevation/Interface | shadow-interface | Panels, dropdowns |
| Elevation/LG | shadow-lg | Modals |
| Elevation/XL | shadow-xl | Popovers |

---

## Icon Sizes

| Figma (px) | Tailwind | Usage |
|------------|----------|-------|
| 12 | size-3 | Tiny icons |
| 14 | size-3.5 | Small icons |
| 16 | size-4 | Default icons |
| 18 | size-4.5 | Medium icons |
| 20 | size-5 | Large icons |
| 24 | size-6 | XL icons |

---

## Component States

### Interactive States

| Figma State | CSS/Tailwind |
|-------------|--------------|
| Default | (base styles) |
| Hover | hover:bg-*-hover |
| Active/Pressed | active:bg-*-selected |
| Focus | focus:ring-2 focus:ring-primary-background |
| Disabled | disabled:opacity-50 disabled:pointer-events-none |

### Selection States

| Figma State | Tailwind |
|-------------|----------|
| Unselected | bg-secondary-background |
| Selected | bg-secondary-background-selected |
| Highlighted | bg-primary-background |
