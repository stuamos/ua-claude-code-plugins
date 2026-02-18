# Example: Complete Guidelines Set

This is a reference example showing what a well-structured guidelines set looks like. Adapted from Figma's official documentation and the Orth design system reference implementation.

---

## Guidelines.md (Entry Point)

````markdown
# Acme Corp Design System Guidelines

## Product Context

Acme Corp is a B2B SaaS dashboard serving enterprise IT teams. The design tone
is **clean, professional, and data-dense** — users manage infrastructure under
time pressure. Interfaces should feel precise and trustworthy.

## Design Philosophy

1. **Data first** — show the most important metric before any chrome
2. **Scannable hierarchy** — users glance, not read; use size and weight to guide the eye
3. **Quiet until urgent** — neutral palette with semantic colour only for status and actions
4. **Consistent density** — compact but never cramped; 8px baseline grid

## Key Rules

- **Never** use hex values directly — always reference `var(--token)` from `theme.css`
- **Never** mix font families — Inter for everything, JetBrains Mono for code only
- **Never** use colour for decoration — colour always communicates meaning

## Available Tokens

Read ALL files in `design-tokens/` before writing code:

| File | Contents |
|------|----------|
| `design-tokens/colors.md` | Semantic colour system (light + dark modes) |
| `design-tokens/typography.md` | Type scale, font families, weights |
| `design-tokens/spacing.md` | Spacing scale + border radius |
| `design-tokens/layout.md` | Breakpoints, grid, container widths |

## Component & Icon Overviews

| File | Contents |
|------|----------|
| `overview-components.md` | Component catalogue, selection guide, general rules |
| `overview-icons.md` | Icon library, sizes, common icons, usage rules |

Read these BEFORE building any UI. Then read the specific component file.

## Available Components

Read the relevant file BEFORE using a component:

| Component | Guidelines file | When to use |
|-----------|----------------|-------------|
| Button | `components/button.md` | Any clickable action |
| Card | `components/card.md` | Content containers, data panels |
| Input | `components/input.md` | Form fields, search, filters |

## Task Routing

- Building a **dashboard panel**? → Read `colors.md`, `spacing.md`, `components/card.md`
- Building a **form**? → Read `typography.md`, `spacing.md`, `components/input.md`
- Building a **data table**? → Read `colors.md`, `typography.md`, `layout.md`
- Adding a **CTA**? → Read `colors.md`, `components/button.md`
````

---

## overview-components.md (Optional — Component Catalogue)

````markdown
# Component Overview

Acme's component library is built on shadcn/ui with custom theming via CSS
custom properties. Always use these components — never build from scratch.

## Available Components

| Component | File | Purpose | When to use |
|-----------|------|---------|-------------|
| Button | `components/button.md` | Clickable actions | Any user-triggered action |
| Card | `components/card.md` | Content containers | Grouping related content, data panels |
| Input | `components/input.md` | Form fields | Text entry, search, filters |
| Badge | `components/badge.md` | Status labels | Tags, counts, state indicators |
| Select | `components/select.md` | Option picker | 4-20 options to choose from |
| Dialog | `components/dialog.md` | Modal overlays | Confirmations, focused tasks |

## Component Selection

Which component do I need?

- User triggers an action → **Button**
- Displaying grouped content → **Card**
- User enters text → **Input**
- Showing a status or count → **Badge**
- User picks from a list → **Select** (4-20 options), **Input** (freeform)
- Needs user confirmation → **Dialog**

## General Rules

- **Never** override component styles with inline `style` props — use variants
- **Never** wrap a component in another clickable element (no `<a>` around `<Button>`)
- All interactive components must have visible focus states
- Prefer controlled components in React (value + onChange)
- Default size is `md` — only use `sm` in dense contexts (tables, toolbars)
````

---

## overview-icons.md (Optional — Icon Reference)

````markdown
# Icon Overview

Acme uses Lucide React as its icon library. Icons are functional — they
reinforce meaning, never decorate.

## Icon Sizes

| Size | Dimensions | Usage |
|------|-----------|-------|
| `16` | 16×16px | Inline with body-sm text, table cells, badges |
| `20` | 20×20px | Inline with body-md text, form field indicators |
| `24` | 24×24px | Buttons, navigation, standalone actions |

## Commonly Used Icons

| Icon | Name | Usage |
|------|------|-------|
| + | `Plus` | Add, create new |
| × | `X` | Close, dismiss, remove |
| ✓ | `Check` | Success, selected, confirmed |
| ⚠ | `AlertTriangle` | Warning states |
| 🔍 | `Search` | Search fields, find actions |
| ⚙ | `Settings` | Configuration, preferences |
| ↗ | `ExternalLink` | Opens in new tab/window |
| 📋 | `Copy` | Copy to clipboard |

## Decision Tree

- Button with text + icon → icon at 20px, left of text
- Icon-only button → icon at 24px, must have `aria-label`
- Status indicator → icon at 16px, paired with Badge
- Navigation item → icon at 20px, left of label
- Decorative only (no meaning) → **don't use an icon**

## Usage Rules

- **Never** use icons without semantic meaning — every icon must communicate something
- **Never** modify icon `strokeWidth` — use the library defaults
- Icon-only buttons always need `aria-label` for accessibility
- Pair icons with text labels where space permits — icons alone are ambiguous
- Use `currentColor` for icon colour — they inherit from their parent element
````

---

## design-tokens/colors.md

````markdown
# Colour Tokens

Acme uses a semantic colour system. Colours communicate meaning — never use
them decoratively. All tokens have light and dark mode variants.

## Naming Pattern

`--color-{role}` or `--color-{role}-{variant}`

## Semantic Roles

| Role | Light | Dark | CSS Variable | Usage |
|------|-------|------|-------------|-------|
| Primary | `#1a1a2e` | `#e2e8f0` | `--primary` | Primary buttons, key actions |
| Primary foreground | `#ffffff` | `#1a1a2e` | `--primary-foreground` | Text on primary |
| Secondary | `#4361ee` | `#4361ee` | `--secondary` | Links, interactive elements |
| Destructive | `#e63946` | `#e63946` | `--destructive` | Errors, delete actions |
| Success | `#2a9d8f` | `#2a9d8f` | `--success` | Confirmations, healthy states |
| Warning | `#e9c46a` | `#e9c46a` | `--warning` | Attention needed |

## Neutral Palette

| Token | Light | Dark | CSS Variable |
|-------|-------|------|-------------|
| Background | `#ffffff` | `#0f0f1a` | `--background` |
| Foreground | `#1a1a2e` | `#e2e8f0` | `--foreground` |
| Card | `#f8f9fa` | `#1a1a2e` | `--card` |
| Muted | `#f1f3f5` | `#2a2a3e` | `--muted` |
| Border | `#dee2e6` | `#3a3a4e` | `--border` |

## Decision Tree

What are you styling?

- Primary CTA → `--primary`
- Destructive action (delete, remove) → `--destructive`
- Success state (saved, completed) → `--success`
- Warning state (attention needed) → `--warning`
- Link or secondary action → `--secondary`
- Disabled state → `--muted`
- Unsure? → `--secondary` (safe default)

## Usage Rules

DO:
```css
.button-primary {
  background: hsl(var(--primary));
  color: hsl(var(--primary-foreground));
}
```

DON'T:
```css
.button-primary {
  background: #1a1a2e;  /* Never hardcode */
  color: white;          /* Use the foreground token */
}
```

- Minimum contrast ratio: 4.5:1 body text, 3:1 large text (WCAG AA)
- In dark mode, primary inverts — the dark colour becomes foreground
- Destructive red is ONLY for errors and destructive actions — never decorative
````

---

## design-tokens/typography.md

````markdown
# Typography Tokens

Acme uses Inter for all UI text and JetBrains Mono for code. The type scale
uses t-shirt sizing with 8 steps.

## Font Families

| Purpose | Family | CSS Variable | Fallback |
|---------|--------|-------------|----------|
| UI text | Inter | `--font-sans` | system-ui, sans-serif |
| Code | JetBrains Mono | `--font-mono` | monospace |

## Type Scale

| Token | Size | Weight | Line Height | Usage |
|-------|------|--------|-------------|-------|
| heading-xl | 36px | 700 | 1.2 | Page titles |
| heading-lg | 30px | 600 | 1.25 | Section headers |
| heading-md | 24px | 600 | 1.3 | Card titles |
| heading-sm | 20px | 600 | 1.35 | Subsection headers |
| body-lg | 18px | 400 | 1.5 | Intro text, emphasis |
| body-md | 16px | 400 | 1.5 | Default body text |
| body-sm | 14px | 500 | 1.4 | Supporting text, captions |
| body-xs | 12px | 500 | 1.4 | Labels, metadata |

## CSS Implementation

```css
.heading-xl {
  font-family: var(--font-sans);
  font-size: 36px;
  font-weight: 700;
  line-height: 1.2;
}
```

## Decision Tree

- Page title → heading-xl
- Section header → heading-lg
- Card/panel title → heading-md
- Subsection → heading-sm
- Default body → body-md (always start here)
- Supporting/secondary → body-sm
- Labels, timestamps → body-xs
- Never use body-xs for primary readable content

## Usage Rules

- Maximum 2 type sizes per card or component
- Use weight (not size) to create emphasis within a text block
- body-md (16px) is the minimum for primary readable content
- body-xs (12px) is only for labels, metadata, and timestamps
````

---

## design-tokens/spacing.md

````markdown
# Spacing Tokens

Acme uses an 8px baseline grid. All spacing values are multiples of 4px.

## Spacing Scale

| Token | Value | CSS Variable | Usage |
|-------|-------|-------------|-------|
| xs | 4px | `--space-xs` | Tight gaps, icon-to-text |
| sm | 8px | `--space-sm` | Inline spacing, compact lists |
| md | 16px | `--space-md` | Default padding, between elements |
| lg | 24px | `--space-lg` | Section gaps, card padding |
| xl | 32px | `--space-xl` | Major section separation |
| 2xl | 48px | `--space-2xl` | Page-level spacing |

## Border Radius

| Token | Value | CSS Variable | Usage |
|-------|-------|-------------|-------|
| sm | 4px | `--radius-sm` | Badges, small chips |
| md | 8px | `--radius-md` | Buttons, inputs |
| lg | 12px | `--radius-lg` | Cards, panels |
| full | 9999px | `--radius-full` | Avatars, pills |

## Decision Tree

- Padding inside a card → `--space-lg` (24px)
- Gap between form fields → `--space-md` (16px)
- Icon next to text → `--space-xs` (4px)
- Between sections on a page → `--space-xl` (32px)
- Button border radius → `--radius-md` (8px)
- Card border radius → `--radius-lg` (12px)
````

---

## design-tokens/layout.md

````markdown
# Layout Tokens

Acme targets desktop-first with responsive breakpoints down to tablet.

## Breakpoints

| Name | Min Width | CSS Variable | Typical Use |
|------|-----------|-------------|-------------|
| sm | 640px | `--breakpoint-sm` | Mobile |
| md | 768px | `--breakpoint-md` | Tablet |
| lg | 1024px | `--breakpoint-lg` | Small desktop |
| xl | 1280px | `--breakpoint-xl` | Desktop |
| 2xl | 1536px | `--breakpoint-2xl` | Large desktop |

## Grid

- Columns: 12
- Gutter: 24px (`--space-lg`)
- Max container width: 1280px
- Page margins: 24px (mobile) → 48px (desktop)

## Patterns

- Dashboard panels: 2-4 columns on desktop, stack on mobile
- Data tables: full-width with horizontal scroll on mobile
- Forms: single column, max-width 560px
- Sidebar navigation: 240px fixed, collapses on tablet
````

---

## components/button.md (Optional — Component-Level)

````markdown
# Button Component

## Variants

| Variant | Usage | CSS Variable |
|---------|-------|-------------|
| `default` | Primary CTA — one per screen area | `--primary` |
| `secondary` | Secondary actions | `--secondary` |
| `destructive` | Delete, remove, dangerous actions | `--destructive` |
| `outline` | Tertiary actions, less emphasis | `--border` |
| `ghost` | Inline actions, icon buttons | transparent |

## Decision Tree

- Most important action on screen → `default`
- Supporting action next to primary → `secondary`
- Delete or irreversible action → `destructive`
- Cancel, dismiss, back → `outline`
- Toolbar/inline action → `ghost`

## Sizes

| Size | Height | Font | Padding |
|------|--------|------|---------|
| `sm` | 32px | body-sm | 12px 16px |
| `default` | 40px | body-md | 12px 20px |
| `lg` | 48px | body-md | 16px 24px |

## Usage Rules

DO:
```tsx
<Button variant="destructive">Delete Account</Button>
```

DON'T:
```tsx
<Button style={{ backgroundColor: 'red' }}>Delete Account</Button>
```

- Maximum 1 primary (default) button per visible area
- Destructive actions should include a confirmation step
- Always include accessible label text — icon-only buttons need `aria-label`
````
