# Design System Palette Audit

Step-by-step workflow for auditing a design system's color palette using `ccr --batch`.

## When to Use

- Auditing text/background color combinations across a design system
- Verifying that a color palette refresh maintains accessibility
- Pre-release accessibility check for a new theme
- Reviewing design tokens for WCAG compliance

## Step 1: Prepare the Input File

Create a text file with one foreground/background pair per line. Use `//` comments to organize by section:

```text
// Primary text on backgrounds
#333333 #ffffff
#333333 #f5f5f5
#333333 #e8e8e8

// Link colors
#0066cc #ffffff
#0066cc #f5f5f5

// Error states
#cc0000 #ffffff
#cc0000 #fff0f0

// Muted/secondary text
#777777 #ffffff
#777777 #f5f5f5

// Button text on colored backgrounds
#ffffff #0066cc
#ffffff #cc0000
#ffffff #28a745
```

### Extracting Pairs from Code

**From CSS/SCSS:** Look for `color` + `background-color` pairings in component styles.

**From design tokens:** Match token roles — e.g., `text.primary` against `bg.surface`, `text.link` against `bg.surface`, `text.error` against `bg.error`.

**Separator:** Space or tab. Use tab separation for functional color formats to avoid ambiguity:

```text
rgb(255, 0, 0)	white
oklch(60% 0.15 50)	#ffffff
```

## Step 2: Run the Audit

**Basic audit** — see results for all pairs:

```bash
cat palette.txt | ccr --batch
```

```text
#333333 #ffffff → 12.63:1 AAA / AAA
#333333 #f5f5f5 → 11.42:1 AAA / AAA
#777777 #ffffff → 4.48:1 Fail / AA
```

**JSON output** — for processing with other tools:

```bash
cat palette.txt | ccr --batch --json
```

**Level check** — pass/fail verdict with exit code:

```bash
cat palette.txt | ccr --batch --level AA
```

**With suggestions** — get accessible alternatives for failing pairs:

```bash
cat palette.txt | ccr --batch --suggest --level AA
```

```text
#333333 #ffffff → Already passes AA
#777777 #ffffff → Suggested: #767676 4.54:1 (AA)
```

### Inline Pairs (Without a File)

Use a heredoc for small audits without creating a file:

```bash
ccr --batch <<'EOF'
#333 #fff
#777 #fff
#999 #fff
EOF
```

## Step 3: Interpret Results

**Human-readable output format:**

```text
<fg> <bg> → <ratio>:1 <normal text level> / <large text level>
```

**Reading the levels:**

| Output | Meaning |
|--------|---------|
| `AAA / AAA` | Passes both normal and large text at AAA |
| `AA / AAA` | Normal text AA, large text AAA |
| `Fail / AA` | Normal text fails, large text passes AA only |
| `Fail / Fail` | Fails all thresholds |

**Exit codes:**

| Code | Meaning |
|------|---------|
| 0 | All pairs pass (or no `--level` specified) |
| 1 | At least one pair fails the `--level` check |
| 2 | At least one parse error (takes priority over level failure) |

## Step 4: Fix Failures

1. Run with `--suggest --level AA` (or `AAA`) to get the closest accessible alternative for each failing pair
2. The suggestion adjusts only lightness in the OkLCH color space, preserving hue and saturation
3. **"Already passes"** — no change needed
4. **"No suggestion available"** — rare; means the target cannot be met by lightness adjustment alone
5. Replace failing colors with suggested values
6. Re-run the audit with updated colors to verify all pairs pass

## CI Integration

Add a contrast check to your CI pipeline:

```bash
# Fail the build if any pair doesn't meet AA
cat design-tokens-pairs.txt | ccr --batch --level AA
```

The exit code is non-zero if any pair fails, which naturally integrates with CI `set -e` or step failure detection.

**With JSON reporting:**

```bash
# Generate a JSON report and check exit code
cat design-tokens-pairs.txt | ccr --batch --level AA --json > contrast-report.json
if [ $? -ne 0 ]; then
  echo "Contrast audit failed. See contrast-report.json for details."
  exit 1
fi
```

**With suggestions in CI output:**

```bash
cat design-tokens-pairs.txt | ccr --batch --suggest --level AA
```

This prints suggestions for failing pairs directly in the CI log, making it easy to see what needs fixing.
