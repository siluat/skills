---
name: color-contrast
description: |
  WCAG 2.1 color contrast checking and accessible color suggestion via the `ccr` CLI.
  Use this skill whenever the user mentions color contrast, accessibility of colors,
  WCAG compliance, contrast ratio, readability of color combinations, foreground/background
  color pairing, design system color audit, a11y colors, or asks if specific colors
  "work together" or are "readable". Also trigger when reviewing CSS/design tokens for
  accessibility, suggesting accessible alternative colors, or setting up CI contrast
  validation.
license: MIT
metadata:
  author: siluat
  version: "1.0.0"
---

# Color Contrast Skill

WCAG 2.1 color contrast checking via the `ccr` CLI, powered by [`@siluat/color-contrast`](https://www.npmjs.com/package/@siluat/color-contrast).

## Prerequisites

```bash
# Run without installing
npx @siluat/color-contrast-cli '<foreground>' '<background>'

# Or install globally for the short `ccr` command
npm install -g @siluat/color-contrast-cli
```

## WCAG 2.1 Contrast Thresholds

| Level | Normal text (< 18pt) | Large text (>= 18pt or >= 14pt bold) |
|-------|----------------------|--------------------------------------|
| AAA   | >= 7:1               | >= 4.5:1                             |
| AA    | >= 4.5:1             | >= 3:1                               |

Large text = 18pt (24px) or above, or 14pt (18.67px) bold or above.

## Decision Tree

```text
What do you need?
├─ Check a single color pair         → Quick Commands below
├─ Check with CI exit codes          → Quick Commands: --level flag
├─ Suggest accessible alternative    → Quick Commands: --suggest flag
├─ Audit multiple color pairs        → references/design-system-audit.md
├─ Understand WCAG criteria in depth → references/wcag-criteria.md
└─ Full CLI reference (all flags)    → references/cli-usage.md
```

## Quick Commands

```bash
# Basic contrast check
ccr '#333' '#fff'

# JSON output (for programmatic parsing)
ccr '#333' '#fff' --json

# CI pass/fail check (exit 0=pass, 1=fail)
ccr '#333' '#fff' --level AA
ccr '#333' '#fff' --level AAA

# Large text threshold
ccr '#777' '#fff' --level AA --size large

# Suggest accessible alternative for failing pair
ccr '#777' '#fff' --suggest --level AA

# Suggest with JSON output
ccr '#777' '#fff' --suggest --level AA --json
```

## Supported Color Formats

HEX (`#rgb`, `#rrggbb`, `#rgba`, `#rrggbbaa`), CSS named colors (148 colors), `rgb()`, `rgba()`, `hsl()`, `hsla()`, `hwb()`, `lab()`, `lch()`, `oklab()`, `oklch()`.

**Shell quoting:** Always single-quote color arguments. `#` is treated as a comment in some shells, and parentheses need quoting:

```bash
ccr '#333' '#fff'
ccr 'rgb(0, 0, 0)' 'hsl(0 0% 100%)'
```

## Exit Codes

| Code | Meaning |
|------|---------|
| 0    | Success, or `--level` check passed |
| 1    | `--level` check failed |
| 2    | Error (invalid color, missing arguments) |

Without `--level`, the CLI always exits 0 (just prints results).

## CLI Availability

If `ccr` is not available, use `npx @siluat/color-contrast-cli` as a drop-in replacement. All examples below use `ccr` for brevity — substitute `npx @siluat/color-contrast-cli` if not installed globally.

```bash
# Check before running
command -v ccr >/dev/null 2>&1 || alias ccr='npx @siluat/color-contrast-cli'
```

## Common Patterns for Agents

**When you encounter color values in code:**
Run `ccr '<fg>' '<bg>' --json` and parse the JSON output to determine compliance.

**When a contrast check fails:**
Use `ccr '<fg>' '<bg>' --suggest --level AA --json` to get the closest accessible foreground color. The suggestion preserves hue and saturation by adjusting only lightness.

**When reviewing CSS or design tokens:**
Collect foreground/background pairs into a text file and pipe to `ccr --batch`. See `references/design-system-audit.md` for the full workflow.

**When integrating into CI:**
Use `ccr '<fg>' '<bg>' --level AA` and check the exit code. Combine with `--json` for structured output alongside the exit code.

## Reference Index

| File | Purpose |
|------|---------|
| [references/wcag-criteria.md](references/wcag-criteria.md) | WCAG 2.1 success criteria 1.4.3, 1.4.6, 1.4.11 — edge cases, non-text contrast |
| [references/cli-usage.md](references/cli-usage.md) | Complete CLI reference: all flags, output formats, batch mode, verbose mode |
| [references/design-system-audit.md](references/design-system-audit.md) | Step-by-step workflow for auditing design system color palettes |
