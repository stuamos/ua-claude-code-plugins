---
name: extraction-methods
description: Use when extracting design tokens from any source — websites, Figma files, or token JSON. Provides extraction pipelines, tool detection logic, input source priority, and CLI commands for Dembrandt, agent-browser, Playwright MCP, Figma MCP, and Tokens Studio.
---

# Extraction Methods Reference

Token extraction converts a design source into structured data for guidelines generation.

## Input Source Priority

Use the highest-priority source available:

| Priority | Source | Tool | Output Quality | Human Review |
|----------|--------|------|---------------|-------------|
| 1 | Tokens Studio JSON | Direct file parse | Very high | None |
| 2 | Figma MCP | `get_variable_defs` | High | Low |
| 3 | Dembrandt CLI | `npx dembrandt` | Medium-high | Medium |
| 4 | agent-browser CLI | `agent-browser eval` | Medium | Medium |
| 5 | Playwright MCP | `browser_evaluate` | Medium | Medium |
| 6 | Manual | User provides tokens | Low | High |

## Tool Detection

Before any browser-based extraction, detect the available tool:

```bash
# Check for agent-browser (preferred — ~93% less context usage)
which agent-browser

# If found → use agent-browser CLI pipeline
# If not found → fall back to Playwright MCP pipeline
```

Log which tool was selected in the extraction output.

## Pipeline 1: Tokens Studio JSON

**When:** User provides `.json` token files from Tokens Studio export.

```bash
# Transform via Style Dictionary
npx token-transformer tokens.json output.json
# Or use sd-transforms for DTCG format
```

**Input format:** JSON with `$value`, `$type` fields (DTCG standard).
**Output:** Direct mapping — highest fidelity, no extraction needed.

## Pipeline 2: Figma MCP

**When:** User provides a Figma file URL and has `FIGMA_API_KEY` set.

**Tools used:** Figma MCP server (`figma-developer-mcp`)

```
1. get_variable_defs → structured colour, spacing, typography tokens
2. create_design_system_rules → agent rule files
3. get_screenshot → visual reference for components
```

**Note:** Enterprise plan required for Variables REST API access.

## Pipeline 3: Dembrandt CLI

**When:** User provides a website URL. Dembrandt gives the best automated website extraction.

```bash
npx dembrandt <url> --save-output --dtcg
```

**Key flags:**

| Flag | Purpose |
|------|---------|
| `--save-output` | Save JSON to disk |
| `--dtcg` | W3C DTCG format (Style Dictionary compatible) |
| `--dark-mode` | Extract dark mode variant |
| `--mobile` | Use mobile viewport |
| `--browser=firefox` | Use Firefox (bypasses Cloudflare) |

**Output:** JSON with confidence scores. Filter to high/medium confidence tokens.

**Tokens extracted:** colours (semantic + palette), typography, spacing, borders, shadows, components, breakpoints, icons, frameworks.

## Pipeline 4: agent-browser CLI (Primary Browser)

**When:** Website URL, agent-browser installed, need direct CSS extraction.

```bash
# Open page (headed by default — check browserMode in state)
agent-browser open <url> --headed

# Extract CSS custom properties from :root
agent-browser eval 'JSON.stringify((() => {
  const s = getComputedStyle(document.documentElement);
  const vars = {};
  for (let i = 0; i < s.length; i++) {
    if (s[i].startsWith("--"))
      vars[s[i]] = s.getPropertyValue(s[i]).trim();
  }
  return vars;
})())'

# Extract from stylesheets (for @layer tokens)
agent-browser eval 'JSON.stringify(Array.from(document.styleSheets)
  .flatMap(s => { try { return Array.from(s.cssRules) } catch(e) { return [] } })
  .filter(r => r.cssText && r.cssText.includes("--"))
  .slice(0, 50)
  .map(r => r.cssText.substring(0, 300)))'

# Screenshot for visual reference
agent-browser screenshot tokens-preview.png

# Close
agent-browser close
```

**Why preferred over Playwright MCP:** ~1,400 tokens per action vs ~7,800. No MCP schema overhead (26+ tool definitions not loaded).

**Headed mode features:**
- `agent-browser highlight @e1` — visual element highlighting
- `agent-browser record start ./session.webm` — session recording
- `agent-browser trace start` / `trace stop trace.zip` — Playwright trace

## Pipeline 5: Playwright MCP (Fallback Browser)

**When:** agent-browser not installed, or need network interception / PDF generation.

```
1. browser_navigate(url)
2. browser_evaluate(css-variable-extraction-script)
3. browser_take_screenshot(tokens-preview.png)
4. browser_close()
```

Same CSS extraction scripts as Pipeline 4, but via MCP tool calls.

## Pipeline 6: Manual

**When:** User provides tokens directly (copy-paste, PDF, brand docs).

Agent reads provided content, extracts token-like values, asks user to confirm before generating guidelines.

## Decision: Which Pipeline?

```
Does the user have Tokens Studio JSON?
  → Pipeline 1 (highest fidelity)
Does the user have a Figma file URL + API key?
  → Pipeline 2 (structured extraction)
Does the user have a website URL?
  ├── Is Dembrandt installed? → Pipeline 3 (best automated)
  ├── Is agent-browser installed? → Pipeline 4 (direct CSS)
  └── Neither? → Pipeline 5 (Playwright fallback)
None of the above?
  → Pipeline 6 (manual)
```

## Browser Mode

Read `browserMode` from `.claude/design-system.json`:
- `"headed"` (default) → append `--headed` to `agent-browser open`
- `"headless"` → no flag (agent-browser default is headless)

Headed mode lets users watch extraction in real-time — builds trust.

## Further Reference

For deeper tool documentation, use Context7 MCP or GitHub:

| Tool | Context7 Library ID | Fallback Search |
|------|-------------------|-----------------|
| agent-browser | `/vercel-labs/agent-browser` | Search Context7 for "agent-browser CLI" |
| Playwright | `/microsoft/playwright` | Search Context7 for "Playwright browser automation" |
| Dembrandt | Not on Context7 | Search GitHub for `nicholasgriffintn/dembrandt` README |
| Figma MCP | `/websites/developers_figma` | Search Context7 for "Figma plugin API" |

If a library ID fails to resolve, fall back to the search column.
