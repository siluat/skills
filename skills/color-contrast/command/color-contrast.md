---
description: Check WCAG color contrast ratios and suggest accessible alternatives. Use when working with colors that need accessibility verification, auditing design system palettes, or validating contrast in CI pipelines.
---

Load the color-contrast skill and help with WCAG color contrast checking: verifying contrast ratios, suggesting accessible alternatives, and auditing color palettes.

## Workflow

### Step 1: Load color-contrast skill

```text
skill({ name: 'color-contrast' })
```

### Step 2: Identify task type from user request

Analyze $ARGUMENTS to determine:

- **Task type**: single pair check, suggestion, batch audit, CI integration, or informational (WCAG criteria question)
- **Output format**: human-readable, JSON, or verbose

Use the decision tree in SKILL.md to select relevant reference files.

### Step 3: Read relevant reference files

| Task | Files to Read |
|------|---------------|
| Check single color pair | SKILL.md Quick Commands (already loaded) |
| Suggest accessible color | SKILL.md Quick Commands (already loaded) |
| Audit design system palette | `references/design-system-audit.md` |
| Full CLI flag reference | `references/cli-usage.md` |
| WCAG criteria questions | `references/wcag-criteria.md` |

### Step 4: Execute task

Run the appropriate `ccr` command(s) and interpret the results.

Key rules:

- Always single-quote color values containing `#` or parentheses
- Use `--json` when parsing output programmatically
- Use `--level` for pass/fail assertions
- Use `--suggest --level` to propose fixes for failing pairs

### Step 5: Summarize

```text
=== Color Contrast Check Complete ===

Task: <check|suggest|audit|ci>
Result: <pass/fail/suggestion details>
WCAG Level: <AA|AAA>

<brief summary of findings and any actions taken>
```

<user-request>
$ARGUMENTS
</user-request>
