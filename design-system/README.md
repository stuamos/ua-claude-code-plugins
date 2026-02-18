# design-system

A Claude Code plugin that creates, audits, and builds against design system guidelines. Manages a multi-brand guidelines library in Figma Make's canonical format and generates visual showcases.

## Commands

| Command | Description |
|---|---|
| `/design-system:setup` | Set up the showcase and guidelines structure in the current project |
| `/design-system:create-guidelines` | Extract design tokens from a source and generate guidelines |
| `/design-system:audit` | Audit code against the active design system guidelines |
| `/design-system:build` | Generate components or pages following the active guidelines |

## Getting Started

1. Install the plugin (see Installation below)
2. Run `/design-system:setup` in your project — this clones the showcase template, creates the guidelines directory, and installs CLI dependencies
3. Run `/design-system:create-guidelines` to extract tokens from a website, Figma file, or Tokens Studio JSON

## Agents

| Agent | Role |
|---|---|
| `guidelines-creator` | Generates guidelines in Figma Make format from normalised tokens |
| `design-auditor` | Checks code compliance against loaded guidelines |
| `component-builder` | Generates components/pages that follow the design system |

## Skills

| Skill | Purpose |
|---|---|
| `guidelines-format` | Figma Make canonical format reference and decision trees |
| `extraction-methods` | Token extraction pipelines (Dembrandt, Playwright, Figma MCP, Tokens Studio) |
| `one-pager-showcase` | React showcase component structure and theme.css pattern |

## MCP Servers

| Server | Purpose | Required Env Var |
|---|---|---|
| Playwright | CSS variable extraction, visual verification | None |
| Figma MCP | Token extraction from Figma files | `FIGMA_API_KEY` |
| Context7 | Documentation lookups during generation | `CONTEXT7_API_KEY` |

## Installation

Add to your project's `.claude/settings.local.json`:

```json
{
  "plugins": [
    {
      "name": "design-system",
      "source": "github:your-org/design-system-plugin"
    }
  ]
}
```

## Prerequisites

- Node.js 18+
- npm or pnpm
- Git (for cloning the showcase template)
- `agent-browser` CLI (installed automatically during `/design-system:setup`, or manually via `npm install -g agent-browser && agent-browser install`)
- Optional: `FIGMA_API_KEY` for Figma file extraction
- Optional: `CONTEXT7_API_KEY` for documentation lookups

### agent-browser

The plugin uses [agent-browser](https://github.com/vercel-labs/agent-browser) for browser-based token extraction and visual verification. It's a CLI wrapper around Playwright designed for AI agents.

The `/design-system:setup` command checks for `agent-browser` and guides you through installation if needed. To install manually:

```bash
npm install -g agent-browser
agent-browser install  # Installs Playwright browser binaries
```

## Showcase Template

The setup command clones the [design-system-showcase](https://github.com/universalagents-ai/design-system-showcase) template into a `showcase/` directory. This is a Vite + React + Tailwind CSS v4 + shadcn/ui + motion app with multi-theme support, dark mode, and interactive component galleries.
