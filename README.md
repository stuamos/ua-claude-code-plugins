# UA Claude Code Plugins

Custom Claude Code plugins for Universal Agents team.

## Available Plugins

- **prototype-mode**: Safe prototyping environment for frontend UI/UX development
- **feature-harness**: Production-ready autonomous feature implementation system with multi-session context management, Linear integration, and Playwright testing
- **feature-harness-mvp**: MVP validation plugin (deprecated - use feature-harness)
- **design-system**: Create, audit, and build against design system guidelines with multi-brand support and visual showcases

## Installation

```bash
/plugin marketplace add universalagents-ai/ua-claude-code-plugins
/plugin install prototype-mode@ua-plugins
/plugin install feature-harness@ua-plugins
/plugin install design-system@ua-plugins
```

## Feature Harness Overview

The Feature Harness plugin provides:
- **📝 Spec Writing**: Guided feature design workflow
- **🔍 Codebase Discovery**: Automatic pattern and architecture detection
- **🎯 Linear Integration**: Issue creation and tracking
- **🤖 Autonomous Implementation**: Multi-session feature development
- **🧪 Playwright Testing**: Automated browser testing
- **💾 Context Preservation**: Artifacts persist across sessions

### Quick Start

```bash
# Design a feature
/write-spec

# Initialize and implement
/feature-harness

# Check progress
/feature-status
```

See [feature-harness/README.md](feature-harness/README.md) for complete documentation.

## Design System Overview

The Design System plugin provides:
- **Token Extraction**: Extract design tokens from websites, Figma files, or token JSON
- **Guidelines Generation**: Generate guidelines in Figma Make canonical format
- **Design Auditing**: Audit codebases against active design system guidelines
- **Showcase Building**: Build interactive visual showcases demonstrating the design system

### Quick Start

```bash
# Set up design system in your project
/design-system:setup

# Extract tokens and create guidelines
/design-system:create-guidelines

# Audit code against guidelines
/design-system:audit

# Build showcase pages
/design-system:build
```

See [design-system/README.md](design-system/README.md) for complete documentation.
