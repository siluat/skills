---
description: Check WCAG color contrast ratios and suggest accessible alternatives. Use when working with colors that need accessibility verification, auditing design system palettes, or validating contrast in CI pipelines.
---

Load the color-contrast skill and help with WCAG color contrast checking: verifying contrast ratios, suggesting accessible alternatives, and auditing color palettes.

## Workflow

### Step 1: Identify task type from user request

Analyze $ARGUMENTS to determine:

- **Task type**: single pair check, suggestion, batch audit, CI integration, or informational (WCAG criteria question)
- **Output format**: human-readable, JSON, or verbose

Use the decision tree in SKILL.md to select relevant reference files.

### Step 2: Read relevant reference files

| Task | Files to Read |
|------|---------------|
| Check single color pair | SKILL.md Quick Commands (already loaded) |
| Suggest accessible color | SKILL.md Quick Commands (already loaded) |
| Audit design system palette | `references/design-system-audit.md` |
| Full CLI flag reference | `references/cli-usage.md` |
| WCAG criteria questions | `references/wcag-criteria.md` |

### Step 3: Execute task

Run the appropriate `ccr` command(s) and interpret the results.

Key rules:

- Always single-quote color values containing `#` or parentheses
- Use `--json` when parsing output programmatically
- Use `--level` for pass/fail assertions
- Use `--suggest --level` to propose fixes for failing pairs

### Step 4: Summarize

Provide a brief summary of the results. Adapt the format to the task type — a single pair check needs just the ratio and pass/fail, while a batch audit benefits from a table of results. For informational questions, answer directly without forcing a structured format.

<user-request>
$ARGUMENTS
</user-request>
