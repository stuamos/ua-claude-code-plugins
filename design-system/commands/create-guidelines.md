---
name: create-guidelines
description: Extract design tokens from a source and generate design system guidelines.
allowed-tools: Bash, Read, Write, Edit, Glob, Grep, Task
argument-hint: [source-url-or-path]
---

## Pre-flight

Check if `.claude/design-system.json` exists and has `"setupComplete": true`.

- If **not set up**: tell the user to run `/design-system:setup` first. Stop here.
- If **set up**: continue.

## Gather Information

1. **Brand name** — ask the user for a brand name if not already provided. Use lowercase-hyphenated format (e.g., `acme-corp`).

2. **Source** — if `$ARGUMENTS` is provided, use it as the source. Otherwise ask what source they have:
   - A website URL
   - A Figma file URL (requires `FIGMA_API_KEY`)
   - A Tokens Studio JSON file path
   - Manual (they'll provide tokens directly)

## Extract Tokens

Use the `extraction-methods` skill to run the appropriate extraction pipeline. This extraction happens at the command level (not in a sub-agent) because MCP tools (Figma MCP, Playwright MCP) are only available here.

### Pipeline Selection

```
Does the user have Tokens Studio JSON?
  → Pipeline 1: Parse JSON directly (Read the file, extract token values)
Does the user have a Figma file URL + FIGMA_API_KEY?
  → Pipeline 2: Use Figma MCP tools (get_variable_defs, create_design_system_rules)
Does the user have a website URL?
  ├── Try Dembrandt first: npx dembrandt <url> --save-output --dtcg
  ├── If Dembrandt unavailable, check: which agent-browser
  │   ├── Found → Pipeline 4: agent-browser open <url> --headed, then eval CSS extraction
  │   └── Not found → Pipeline 5: Use Playwright MCP browser_navigate + browser_evaluate
  └── Read browserMode from .claude/design-system.json for headed/headless preference
No source?
  → Pipeline 6: Ask user to provide tokens manually
```

### Browser Extraction (Pipelines 4 & 5)

For website URLs, the user should see the extraction happening in real-time (headed browser). Extract CSS custom properties:

**agent-browser (preferred):**
```bash
agent-browser open <url> --headed
agent-browser eval 'JSON.stringify((() => {
  const s = getComputedStyle(document.documentElement);
  const vars = {};
  for (let i = 0; i < s.length; i++) {
    if (s[i].startsWith("--"))
      vars[s[i]] = s.getPropertyValue(s[i]).trim();
  }
  return vars;
})())'
agent-browser screenshot tokens-preview.png
agent-browser close
```

**Playwright MCP (fallback):**
Use `browser_navigate`, `browser_evaluate` (same JS extraction script), `browser_take_screenshot`, `browser_close`.

### Normalise

Convert extracted data into an intermediate token format:

```json
{
  "brandName": "acme-corp",
  "source": "url:https://example.com",
  "colors": { "primary": { "light": "#0d1426", "dark": "#e2e8f0" } },
  "typography": { "fontSans": "Inter, system-ui, sans-serif" },
  "spacing": { "xs": "0.25rem", "sm": "0.5rem" },
  "layout": { "breakpointSm": "640px" }
}
```

## Generate Guidelines

Launch the `guidelines-creator` agent, passing the normalised token data and brand name.

The agent will:
1. Generate `guidelines/<brand>/` directory with all files in Figma Make format
2. Update `showcase/src/theme.css` with CSS custom property mappings
3. Update `.claude/design-system.json` state (set active brand, add brand entry)

## Preview Showcase

After the guidelines-creator agent completes, launch the showcase so the user sees their brand applied immediately.

1. **Read state** — load `.claude/design-system.json` to get `showcasePath` (default `showcase/`).

2. **Start dev server** — run in background so it doesn't block:
   ```bash
   cd <showcasePath> && npm run dev &
   ```
   Wait a few seconds for the server to start. If port 5173 is already in use, check if there's already a dev server running — if so, reuse it.

3. **Open browser** — always use headed mode so the user can see the showcase, regardless of the `browserMode` preference in state:
   ```bash
   # Check if agent-browser is available
   which agent-browser

   # Always headed for preview:
   agent-browser open http://localhost:5173 --headed
   ```
   If `agent-browser` is not installed, fall back to Playwright MCP `browser_navigate`.

4. **Select the new brand theme** — the showcase has a theme switcher in the header. Use `agent-browser` to:
   - Click the brand theme dropdown
   - Select the newly created brand name (the `activeBrand` from state)
   - This applies the brand's colour tokens, radius, and any other themed properties

5. **Leave the browser open** — do not close it. The user can explore the showcase, switch between light/dark mode, and navigate the foundation pages to see their tokens in action.

## After Completion

The generated guidelines are a **DRAFT**. Present a summary of created files and remind the user:

- The showcase is running at `http://localhost:5173` with their brand theme active
- They can explore the foundation pages (Colors, Typography, Spacing, Components) to see their tokens
- They can use `/design-system:build` to add template pages demonstrating their design system in product contexts
- They can run `/design-system:create-guidelines` again in enhance mode to add missing tokens or component docs
- Guidelines should be reviewed before considering them final
