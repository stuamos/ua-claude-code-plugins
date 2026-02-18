---
name: audit
description: Audit against the active design system guidelines. Supports codebase, URL, Figma, brand book, or manual input.
allowed-tools: Bash, Read, Write, Edit, Glob, Grep, Task
argument-hint: [source-url-path-or-mode]
---

## Pre-flight

1. Check if `.claude/design-system.json` exists and has `"setupComplete": true`.
   - If **not set up**: tell the user to run `/design-system:setup` first. Stop here.

2. Read state to get the list of available brands (`brands` object) and `activeBrand`.
   - If no brands exist: tell the user to run `/design-system:create-guidelines` first. Stop here.

## Identify Brand

Determine which brand to audit against. The user may want to audit against any brand, not just the active one.

- If `$ARGUMENTS` includes a brand name that matches a key in `brands` → use that brand
- Otherwise, ask the user which brand to audit against. List available brands from the state file.
- Default to `activeBrand` if the user doesn't specify.

Verify `guidelines/<brand>/Guidelines.md` exists. If not, tell the user to create guidelines for that brand first. Stop here.

Store the guidelines path: `guidelines/<brand>/` — this is passed to the agent (the agent reads the files, not the command).

## Determine Audit Target

If `$ARGUMENTS` is provided, detect the mode automatically:

- Starts with `http://` or `https://` → **URL audit** (unless it contains `figma.com` → **Figma audit**)
- Contains `figma.com/` → **Figma audit**
- Is a file/directory path on disk → **Codebase audit**
- Ends with `.pdf` or other document extension → **Brand book audit**
- Ends with `.json` → could be token JSON, treat as **Brand book audit**

If no arguments or ambiguous, ask the user:

"What do you want to audit against the **<brand>** guidelines?" (where `<brand>` is the identified brand)
1. **Codebase** — scan local files for compliance
2. **Live URL** — extract tokens from a web page
3. **Figma file** — extract from Figma
4. **Brand book/document** — compare written rules or token files
5. **Manual** — paste content to compare

## Extract Current State

Use the `extraction-methods` skill to run the appropriate pipeline. Extraction happens at the command level because MCP tools are only available here.

### URL mode

Read `browserMode` from `.claude/design-system.json` for headed/headless preference.

1. Check: `which agent-browser`
2. If available: open the URL, extract CSS custom properties (same JS snippet as create-guidelines), take a screenshot, close.
3. If not: use Playwright MCP tools (`browser_navigate`, `browser_evaluate`, `browser_take_screenshot`, `browser_close`).

Normalise extracted tokens into the intermediate format (same as create-guidelines).

### Figma mode

Use Figma MCP tools (`get_variable_defs`) to extract structured tokens. Normalise into intermediate format.

### Brand book mode

Read the document file. Extract colour values, typography specs, spacing definitions, and any written rules. Normalise where possible.

### Codebase mode

No extraction needed — the auditor agent will scan files directly. Determine target paths: use user-specified paths, or ask, or scan common directories (`src/`, `app/`, `components/`).

### Manual mode

Accept user input as-is.

## Dispatch Auditor Agents

Launch the `design-auditor` agent via the Task tool.

Pass to the agent:
- **Audit mode** — `codebase`, `url-tokens`, `figma-tokens`, `brand-book`, or `manual`
- **Audit scope** — `colors`, `typography`, `spacing`, `layout`, `components`, or `all`
- **Brand name** — the identified brand
- **Guidelines path** — `guidelines/<brand>/` (the agent reads the files itself)
- **Extracted data** — normalised tokens, design notes, or content (for non-codebase modes)
- **Target paths** — directories/files to scan (for codebase mode)

For scope `all`, consider dispatching multiple agents in parallel — one per guideline category — for faster results.

## Aggregate & Write Report

Collect findings from all agent calls. Build the report:

```markdown
# Design System Audit Report

**Brand:** <brand>
**Date:** <today>
**Audit type:** <mode description>
**Target:** <what was audited>

## Summary

| Severity | Count |
|----------|-------|
| Critical | N |
| Warning  | N |
| Suggestion | N |

## Critical Violations
(numbered list from agent findings)

## Warnings
(numbered list)

## Suggestions
(numbered list)

## Next Steps

Run `/design-system:build` to create showcase pages reflecting the correct guidelines.
```

Save to `.claude/design-system-audits/<brand>/YYYY-MM-DD_<audit-type>.md`

Audit type values: `codebase-scan`, `url-audit`, `figma-audit`, `brand-book-audit`, `manual-audit`.

## Update State

Write `lastAudit` to `.claude/design-system.json`:

```json
{
  "lastAudit": {
    "brand": "<brand>",
    "timestamp": "<ISO timestamp>",
    "type": "<audit-type>",
    "violations": { "critical": 0, "warning": 0, "suggestion": 0 },
    "reportPath": ".claude/design-system-audits/<brand>/YYYY-MM-DD_<audit-type>.md"
  }
}
```

## After Completion

Present a summary of findings. Offer next steps:

- "Run `/design-system:build` to create showcase pages reflecting the correct guidelines."
- If critical violations exist, suggest reviewing and updating guidelines first with `/design-system:create-guidelines`.
