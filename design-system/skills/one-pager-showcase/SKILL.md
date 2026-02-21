---
name: one-pager-showcase
description: Use when generating, updating, or previewing the design system showcase. Provides the Vue 3 component architecture, multi-theme CSS pattern, shadcn-vue usage, route/navigation structure, and light/dark theme switching for the showcase template.
---

# Showcase Template Reference

The showcase is a Vite + Vue 3 + Tailwind CSS v4 + shadcn-vue template that renders a visual preview of a design system's tokens and components. It supports multiple brand themes and light/dark mode switching.

## Architecture

```
showcase/src/
├── main.ts                          # Vue entry point (imports globals.css, mounts App)
├── App.vue                          # Root component — renders <AppShell />
├── globals.css                      # Tailwind imports + @theme inline bridge (NEVER MODIFY)
├── themes/
│   ├── default.css                  # shadcn neutral defaults — :root + .dark (NEVER MODIFY)
│   └── [brand].css                  # Brand theme overrides (created per brand)
├── components/
│   ├── ui/                          # shadcn-vue components (50+ full set)
│   ├── layout/
│   │   ├── AppShell.vue             # TooltipProvider + Header + Sidebar + <RouterView />
│   │   ├── Header.vue              # Brand dropdown + dark mode toggle + mobile menu
│   │   ├── Sidebar.vue             # RouterLink navigation (Foundations + Templates groups)
│   │   └── PageTransition.vue      # Vue <Transition> fade-in-up wrapper
│   ├── foundations/
│   │   ├── ColorPalette.vue         # Reads CSS vars, renders grouped swatches
│   │   ├── TypographyScale.vue      # Font families, heading scale, weights
│   │   ├── SpacingScale.vue         # Spacing bars, border radius, spacing-in-context
│   │   ├── ComponentGallery.vue     # 10 shadcn-vue component sections with variants
│   │   └── GallerySection.vue       # Reusable section wrapper for gallery items
│   └── home/
│       └── HomePage.vue             # Hero, live preview, quick links, how-it-works
├── pages/
│   ├── Home.vue                     # Landing page
│   ├── Colors.vue                   # Color palette foundation
│   ├── Typography.vue               # Type scale foundation
│   ├── Spacing.vue                  # Spacing foundation
│   ├── Components.vue               # Component gallery foundation
│   └── templates/
│       └── Gallery.vue              # Template gallery page
├── composables/
│   ├── useBrandTheme.ts             # Discovers themes from stylesheets, toggles body class
│   ├── useColorMode.ts              # Light/dark/system mode with localStorage persistence
│   ├── useThemeObserver.ts          # Watches for theme CSS changes
│   └── useMobile.ts                 # Responsive breakpoint detection
├── router/
│   └── index.ts                     # Vue Router with createWebHistory
└── lib/
    └── utils.ts                     # cn() helper (clsx + tailwind-merge)
```

## CSS Architecture (Three-Layer)

### Layer 1: globals.css (NEVER MODIFY)

Contains three things:
1. **Tailwind imports** — `@import "tailwindcss"` + shadcn plugin + theme imports
2. **`@theme inline` bridge** — Maps CSS custom properties to Tailwind utilities (e.g., `--color-primary: var(--primary)`). This is a write-once mapping that connects the CSS variable system to Tailwind's class-based system.
3. **`@layer base`** — Base resets (border-color, body styles) + font cascade rules

```css
@import "tailwindcss";
@plugin "@tailwindcss/typography";
@import "./themes/default.css";
@import "./themes/[brand].css";  /* ← add new brand imports here */

@custom-variant dark (&:is(.dark *));

@theme inline {
  --radius-sm: calc(var(--radius) - 4px);
  --radius-md: calc(var(--radius) - 2px);
  --radius-lg: var(--radius);
  --color-background: var(--background);
  --color-foreground: var(--foreground);
  --color-primary: var(--primary);
  --font-sans: var(--font-sans, ui-sans-serif, system-ui, sans-serif);
  --font-display: var(--font-display, var(--font-sans));
  --font-mono: var(--font-mono, ui-monospace, monospace);
  /* ... 40+ mappings ... */
}

@layer base {
  * { @apply border-border; }
  body { @apply bg-background text-foreground; }
  .theme-container { font-family: var(--font-sans, ui-sans-serif, system-ui, sans-serif); }
  code, kbd, samp, pre, .font-mono { font-family: var(--font-mono, ui-monospace, monospace); }
}
```

**Why font variables need explicit `font-family` rules:** Tailwind v4's `@theme inline` inlines values at build time — utility classes like `font-sans` get the resolved fallback baked in, not a `var()` reference. Colors work because they use a two-variable indirection (`--color-primary` → `var(--primary)`), but fonts self-reference. The `@layer base` rules on `.theme-container` ensure brand font overrides cascade at runtime.

### Layer 2: themes/default.css (NEVER MODIFY)

The fallback theme. Contains `:root` and `.dark` blocks with all semantic CSS variables in oklch format:

```css
:root {
  --background: oklch(1 0 0);
  --foreground: oklch(0.145 0 0);
  --primary: oklch(0.205 0 0);
  --primary-foreground: oklch(0.985 0 0);
  /* ... all semantic tokens ... */
}

.dark {
  --background: oklch(0.145 0 0);
  --foreground: oklch(0.922 0 0);
  /* ... dark overrides ... */
}
```

### Layer 3: themes/[brand].css (YOU CREATE)

Brand theme overrides using CSS class selectors:

```css
.theme-[brand] .theme-container,
.theme-[brand] [data-radix-popper-content-wrapper] {
  --primary: oklch(...);
  --primary-foreground: oklch(...);
  --background: oklch(...);
  /* ... all semantic variables ... */
}

:is(.theme-[brand] .theme-container,
    .theme-[brand] [data-radix-popper-content-wrapper]):is(.dark *) {
  --primary: oklch(...);
  --background: oklch(...);
  /* ... dark mode overrides ... */
}
```

**Key rules for brand theme files:**
- Use **oklch** colour format (matches shadcn/ui v4 convention)
- Include `[data-radix-popper-content-wrapper]` to scope popups/dropdowns (reka-ui uses the same attribute)
- Include `:is(.dark *)` variant for dark mode
- After creating, add `@import "./themes/[brand].css";` to `globals.css` (after existing theme imports, before `@custom-variant`)

### Font Loading

Brand fonts must be loaded before the CSS variables reference them:
- **Google Fonts:** Add `<link>` tag to `showcase/index.html` `<head>` (do NOT use `@import url(...)` in CSS — causes ordering errors when Vite bundles nested imports)
- **Self-hosted:** `@font-face` declarations in the brand CSS file, pointing to `showcase/public/fonts/[brand]/`

## Two-Axis Theming

The showcase supports two independent theme axes:

1. **Brand theme** — which brand's colours/tokens to show (`.theme-[brand]` class on `<body>`)
2. **Color mode** — light or dark (`.dark` class on `<html>` via custom composable)

These are independent: any brand works with either light or dark mode.

### How Brand Switching Works

`useBrandTheme.ts` composable:
1. Scans loaded stylesheets for `.theme-*` selectors to discover available brands
2. Toggles `theme-[brand]` class on `<body>`
3. Persists selection to localStorage
4. Header dropdown renders all discovered brands

### How Dark Mode Works

`useColorMode.ts` composable with manual class toggling:
- Adds/removes `.dark` class on `<html>` via `document.documentElement.classList`
- Supports three modes: light, dark, system
- Listens to `prefers-color-scheme` media query for system mode
- Persists selection to localStorage
- Header toggle button switches between light/dark/system
- All theme layers (default + brand) respond to `.dark` automatically

## Routes & Navigation

### Route Table

| Route | Page | Group |
|---|---|---|
| `/` | Home (landing) | — |
| `/foundations/colors` | Color palette | Foundations |
| `/foundations/typography` | Type scale | Foundations |
| `/foundations/spacing` | Spacing & radius | Foundations |
| `/foundations/components` | Component gallery | Foundations |
| `/templates/*` | Agent-added pages | Templates |

### Navigation Structure (Sidebar.vue)

Two groups:
- **Foundations** — built-in pages (Colors, Typography, Spacing, Components)
- **Templates** — agent-added pages (initially shows Gallery page)

Uses `<RouterLink>` with active state detection via `useRoute().path`.

### Adding a Template Page

1. Create `src/pages/templates/[PageName].vue` — use `<script setup lang="ts">` with template content
2. Add route in `src/router/index.ts` with lazy import:
   ```ts
   {
     path: '/templates/my-page',
     component: () => import('@/pages/templates/MyPage.vue'),
   }
   ```
3. Add nav item in `src/components/layout/Sidebar.vue` under Templates group:
   ```vue
   <RouterLink
     to="/templates/my-page"
     :class="cn(navLinkClass, route.path === '/templates/my-page' && 'bg-accent text-accent-foreground')"
   >
     <SomeIcon class="size-4" />
     My Page
   </RouterLink>
   ```
4. Import a Lucide icon from `lucide-vue-next` for the nav item

## Token Mapping: Guidelines → Theme CSS

When creating a brand theme file, map guideline tokens to shadcn/ui semantic variables:

```
Guidelines Token                →  CSS Variable            →  Tailwind Class / Usage
colors.md: primary (light)      →  --primary               →  bg-primary, text-primary
colors.md: primary (dark)       →  --primary (.dark)       →  (same classes, dark mode)
typography.md: fontSans          →  --font-sans             →  font-sans
typography.md: fontDisplay       →  --font-display          →  font-display
typography.md: fontMono          →  --font-mono             →  font-mono
spacing.md: radius               →  --radius                →  rounded-sm/md/lg
spacing.md: xs/sm/md/lg/xl/...  →  --space-xs/sm/md/...    →  Read by SpacingScale.vue
layout.md: containerMaxWidth     →  --container-max-width   →  Read by foundation components
layout.md: gridColumns           →  --grid-columns          →  Read by foundation components
layout.md: gridGutter            →  --grid-gutter           →  Read by foundation components
```

### Decision: How to Map Values

```
Is it a shadcn/ui semantic colour?
  → Use oklch format: oklch(0.205 0 0)
Is it a custom spacing/sizing token?
  → Use rem values: 0.5rem
Is it a font family?
  → Use standard CSS font stack: "Inter", system-ui, sans-serif
Is it a colour not in shadcn/ui's set?
  → Add as custom property: --brand-accent: oklch(...)
```

## Showcase Components

### Foundation Components (DO NOT MODIFY)

| Component | What It Shows |
|---|---|
| `ColorPalette.vue` | Reads CSS vars via `getComputedStyle`, groups by role (Core, Semantic, Border, Chart), card swatches |
| `TypographyScale.vue` | Font families, heading scale (h1-h6), body sizes, font weights grid, prose |
| `SpacingScale.vue` | Visual bars for 15 spacing values, border radius showcase, spacing-in-context |
| `ComponentGallery.vue` | 10 sections: buttons, cards, inputs, badges, alerts, dialog, tabs, accordion, toast, table |
| `GallerySection.vue` | Reusable wrapper for gallery section layout |

### Layout Components (DO NOT MODIFY)

| Component | Purpose |
|---|---|
| `AppShell.vue` | Wraps TooltipProvider, renders Header + Sidebar + `<RouterView>` with PageTransition |
| `Header.vue` | Brand theme dropdown (via `useBrandTheme`), dark mode toggle (via `useColorMode`), mobile hamburger menu with Sheet drawer |
| `Sidebar.vue` | Grouped RouterLink navigation with Lucide icons |
| `PageTransition.vue` | Vue `<Transition>` wrapper: fade-in-up animation on page enter |

## shadcn-vue Components

The template includes the **full set** (50+ components) via shadcn-vue (built on reka-ui primitives). Key ones used in the gallery:

| Component | Showcase Purpose |
|---|---|
| Button | 6 variants + 3 sizes + icon/loading states |
| Card | Basic, interactive (with footer actions), notification |
| Input, Textarea, Select | Form field types |
| Checkbox, Radio, Switch, Slider | Toggle/selection controls |
| Badge | 4 variants (default, secondary, destructive, outline) |
| Alert | Info and destructive variants |
| Dialog | Modal with trigger, header, footer |
| Tabs | 3-tab content switching |
| Accordion | 3-item collapsible FAQ |
| Table | 3-row data table with badges and actions |
| Toast (sonner) | Default, success, error variants |

## Transition Integration

Uses Vue's built-in `<Transition>` component for:
- **Page transitions** — `PageTransition.vue` wrapper (fade + slide up, 200ms ease-out via scoped CSS)
- **Component reveals** — foundation components can use `<Transition>` on mount

CSS transition classes follow Vue's naming convention:
```css
.page-enter-active { transition: opacity 0.2s ease-out, transform 0.2s ease-out; }
.page-leave-active { transition: opacity 0.15s ease-in; }
.page-enter-from { opacity: 0; transform: translateY(12px); }
.page-leave-to { opacity: 0; }
```

Keep animations subtle — the showcase highlights the design system, not animation skill.

## Preview

```bash
cd showcase && npm run dev
# Opens http://localhost:5173
```

Vite's HMR means changes to theme CSS files reflect instantly — no page reload needed.

## Further Reference

For component usage and API details, use Context7 MCP:

| Library | Context7 Library ID | Fallback Search |
|---------|-------------------|-----------------|
| shadcn-vue | `/houseofcat/shadcn-vue` | Search Context7 for "shadcn vue components" |
| Tailwind CSS | Search Context7 for "Tailwind CSS" | — |
| reka-ui | Search Context7 for "reka-ui" | — |
| Vue Router | Search Context7 for "vue-router" | — |

Query with specific component names (e.g. "shadcn-vue button variants") for targeted results.
