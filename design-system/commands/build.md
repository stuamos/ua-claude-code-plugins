---
name: build
description: Build showcase pages that demonstrate the active design system applied to real product contexts.
allowed-tools: Bash, Read, Write, Edit, Glob, Grep, Task
argument-hint: [what-to-build]
---

## Pre-flight

1. Check if `.claude/design-system.json` exists and has `"setupComplete": true`.
   - If **not set up**: tell the user to run `/design-system:setup` first. Stop here.

2. Check if the showcase directory exists (read `showcasePath` from state, default `showcase/`).
   - If **missing**: tell the user to run `/design-system:setup` to initialise the showcase. Stop here.

3. Read `activeBrand` from state. If no active brand, tell the user to run `/design-system:create-guidelines` first. Stop here.

## Load Guidelines

Read `guidelines/<activeBrand>/Guidelines.md` — this is the entry point. Follow its routing to load relevant sub-files:

- `design-tokens/colors.md` — colour tokens, light/dark modes
- `design-tokens/typography.md` — type scale, fonts
- `design-tokens/spacing.md` — spacing scale, radius
- `design-tokens/layout.md` — breakpoints, grid
- `components/*.md` — per-component guidelines (if they exist)

Assess completeness: note which token categories and component docs are available vs missing.

## Discovery

If `$ARGUMENTS` is provided, use it as the build specification. Otherwise, ask the user:

1. **Product context** — What kind of product is this? (SaaS dashboard, mobile app, e-commerce, fitness tracker, financial platform, etc.)
2. **Key screens** — Which screens demonstrate the design system best? (login, dashboard, settings, profile, landing page, etc.)
3. **Brand personality** — Any specific qualities to emphasise? (minimal, bold, corporate, playful, etc.)

## Assess & Enhance Guidelines

Review the loaded guidelines against what the build requires. Identify gaps:

- **Token gaps** — missing tokens the build needs (e.g., no `destructive` colour, no `font-mono`, missing breakpoints)
- **Component guidelines** — the build needs component patterns (cards, forms, navigation) but no component docs exist
- **Overview files** — `overview-components.md` or `overview-icons.md` would help define what's available

If gaps exist, present a summary to the user and offer to enhance the guidelines before building.

If the user agrees, launch the `guidelines-creator` agent in **enhance mode** via the Task tool. Pass:

- **Brand name** — the active brand
- **Token gaps** — specific missing tokens to add, with suggested values where possible
- **Component docs needed** — list of components requiring guideline documentation
- **Overview files needed** — whether overview-components and/or overview-icons are required

The guidelines-creator will update token files, create component docs, update Guidelines.md routing, and **update theme.css** to reflect any new tokens. This is critical — theme.css is the bridge between guidelines and the showcase, and must stay in sync.

Use Context7 MCP for documentation lookups (shadcn/ui components, Tailwind utilities, React patterns) to inform the enhancement request.

Enhance guidelines **before** delegating to the component-builder agent, so the agent receives complete guidelines and an up-to-date theme.css.

## Plan Showcase Pages

Based on the product context, propose a set of showcase pages to build. Present the plan to the user:

```
Proposed showcase pages for <brand>:
1. <Page name> — <what it demonstrates>
2. <Page name> — <what it demonstrates>
3. <Page name> — <what it demonstrates>
```

Wait for user approval or adjustments before building.

## Build

For each approved page, launch the `component-builder` agent via the Task tool. Pass:

- **Page specification** — name, purpose, key components needed
- **Brand name** — the active brand
- **Guidelines content** — the full loaded guidelines (tokens + any component docs)
- **Tech stack context** — from `package.json` in the showcase directory and any relevant `CLAUDE.md` sections
- **Showcase structure** — existing pages and components in the showcase so the agent understands what's already there

The agent will build the page and self-validate using agent-browser headless.

## Visual Validation

After the agent returns, validate the build visually:

1. Start the showcase dev server if not running: `cd <showcasePath> && npm run dev`
2. Open the showcase in agent-browser headed mode so the user sees it:
   ```bash
   agent-browser open http://localhost:5173 --headed
   ```
3. Navigate to each built page, take screenshots, demonstrate interactions
4. Present to the user: "Does this look right?"

## Iterate

If the user has feedback:
- **Guidelines feedback** — re-launch the `guidelines-creator` agent in enhance mode to update token files, component docs, or add missing definitions. It will also update theme.css to stay in sync.
- **Build feedback** — re-launch the `component-builder` agent for specific pages that need changes, passing the updated guidelines.
- Re-validate visually after each round of changes.
- Both guidelines and showcase pages evolve together — repeat until the user is satisfied with both.

## After Completion

Summarise what was built and enhanced:
- **Showcase pages** created and their locations
- **Guidelines enhanced** — any new token values, component docs, or overview files added
- **Guidelines applied** — which guidelines informed each page and how
- Any remaining gaps or suggestions for further work
