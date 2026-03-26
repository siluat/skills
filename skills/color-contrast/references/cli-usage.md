# CLI Reference — `ccr`

## Installation

```bash
# Global install (registers `ccr` command)
npm install -g @siluat/color-contrast-cli

# Run without installing
npx @siluat/color-contrast-cli '<foreground>' '<background>'
bunx @siluat/color-contrast-cli '<foreground>' '<background>'
```

## Basic Usage

```bash
ccr '<foreground>' '<background>'
```

```text
Contrast ratio: 12.63:1
Normal text: AAA ✓
Large text:  AAA ✓
```

## Flag Reference

| Flag | Value | Default | Description |
|------|-------|---------|-------------|
| `--json` | — | — | JSON output on stdout |
| `--level` | `AA` or `AAA` | — | Exit code check: 0 if passes, 1 if fails |
| `--size` | `normal` or `large` | `normal` | Text size threshold for `--level`. Requires `--level` |
| `--suggest` | — | — | Suggest closest accessible foreground. Requires `--level` |
| `--verbose` | — | — | Full conversion trace. Cannot combine with `--json` |
| `--batch` | — | — | Read color pairs from stdin. Cannot combine with `--verbose` |
| `--help` | — | — | Show help message |
| `--version` | — | — | Show version number |

## Flag Combinations

### Valid Combinations

| Combination | Stdout | Exit Code |
|-------------|--------|-----------|
| (no flags) | Human-readable result | 0 |
| `--json` | `{"ratio":N,"normalText":"...","largeText":"..."}` | 0 |
| `--level AA` | (no stdout) | 0 or 1 |
| `--level AA --json` | JSON object | 0 or 1 |
| `--level AA --size large` | (no stdout) | 0 or 1 |
| `--suggest --level AA` | Suggestion text | 0 |
| `--suggest --level AA --json` | JSON with original + suggested | 0 |
| `--verbose` | Full conversion trace | 0 |
| `--verbose --level AA` | Full trace | 0 or 1 |
| `--suggest --level AA --verbose` | Full trace + suggestion details | 0 |

### Invalid Combinations

| Combination | Reason |
|-------------|--------|
| `--verbose --json` | Verbose output is human-readable only |
| `--batch --verbose` | Verbose trace not supported for batch |
| `--size` without `--level` | Size threshold only applies to level checks |
| `--suggest` without `--level` | Suggestion needs a target level |

## JSON Output Schemas

**Basic check:**

```json
{"ratio":12.63,"normalText":"AAA","largeText":"AAA"}
```

**With `--suggest`:**

```json
{
  "original":{"ratio":4.48,"normalText":"Fail","largeText":"AA"},
  "suggested":{"color":"#767676","ratio":4.54,"normalText":"AA","largeText":"AAA"}
}
```

`suggested` is `null` when the pair already passes or no solution exists.

**Batch:**

```json
[
  {"foreground":"#000","background":"#fff","ratio":21,"normalText":"AAA","largeText":"AAA"},
  {"foreground":"#666","background":"#999","ratio":2.02,"normalText":"Fail","largeText":"Fail"}
]
```

**Batch with errors:**

```json
[
  {"foreground":"#000","background":"#fff","ratio":21,"normalText":"AAA","largeText":"AAA"},
  {"foreground":"invalid","background":"#fff","error":"Invalid color: \"invalid\"..."}
]
```

## Batch Mode

Read multiple color pairs from stdin:

```bash
echo -e "#000 #fff\n#333 #ccc\n#666 #999" | ccr --batch
```

```text
#000 #fff → 21:1 AAA / AAA
#333 #ccc → 7.87:1 AAA / AAA
#666 #999 → 2.02:1 Fail / Fail
```

### Input Format

- One foreground/background pair per line
- Space or tab separated
- Lines starting with `//` are comments (skipped)
- Blank lines are skipped
- Functional colors (e.g., `rgb()`, `oklch()`) handled by bracket-aware splitting

```text
// Primary text
#333333 #ffffff
#333333 #f5f5f5

// Functional colors work too
rgb(255, 0, 0)	white
oklch(60% 0.15 50)	#ffffff
```

### Batch Flag Combinations

| Combination | Behavior |
|-------------|----------|
| `--batch` | Human-readable results |
| `--batch --json` | JSON array |
| `--batch --level AA` | Exit 0 if all pass, 1 if any fail |
| `--batch --suggest --level AA` | Suggestions for failing pairs |
| `--batch --suggest --level AA --json` | JSON with original + suggested for each pair |

### Batch Exit Codes

- 0 = all pairs pass (or no `--level` specified)
- 1 = at least one pair fails `--level` check
- 2 = at least one parse error (takes priority over level failure)

Invalid lines are reported as errors and processing continues for remaining lines.

## Verbose Mode

Shows the full conversion trace:

```bash
ccr 'oklch(60% 0.15 50)' white --verbose
```

```text
Foreground: oklch(60% 0.15 50)
  -> Parsed as OKLCH: L=0.6, C=0.15, H=50
  -> Gamut mapped to sRGB: rgb(196, 96, 22)
Background: white
  -> Parsed as NAMED: rgb(255, 255, 255)
Alpha compositing: not needed (both opaque)
Relative luminance: fg=0.2017, bg=1
Contrast ratio: 4.17:1
Normal text: Fail ✗
Large text:  AA ✓
```

With `--suggest`:

```bash
ccr '#777' '#fff' --suggest --level AA --verbose
```

```text
Foreground: #777
  -> Parsed as HEX: rgb(119, 119, 119)
Background: #fff
  -> Parsed as HEX: rgb(255, 255, 255)
Alpha compositing: not needed (both opaque)
Relative luminance: fg=0.1845, bg=1
Contrast ratio: 4.48:1
Normal text: Fail ✗
Large text:  AA ✓
Suggestion:
  Original OkLCH: L=0.5693, C=0, H=180
  Suggested OkLCH: L=0.5658, C=0, H=180
  Direction: darker
  Suggested foreground: #767676
  Contrast ratio: 4.54:1 (AA)
```

## Supported Color Formats

| Format | Examples |
|--------|----------|
| HEX | `#rgb`, `#rrggbb`, `#rgba`, `#rrggbbaa` |
| Named | 148 CSS named colors: `red`, `navy`, `rebeccapurple`, `transparent` |
| RGB | `rgb(255 0 0)`, `rgb(255 0 0 / 0.5)`, `rgba(255, 0, 0, 0.5)` |
| HSL | `hsl(120 100% 50%)`, `hsl(120 100% 50% / 0.5)`, `hsla(120, 100%, 50%, 0.5)` |
| HWB | `hwb(120 0% 0%)`, `hwb(120 0% 0% / 0.5)` |
| LAB | `lab(50% 40 59.5)`, `lab(50% 40 59.5 / 0.5)` |
| LCH | `lch(52.2% 72.2 50)`, `lch(52.2% 72.2 50 / 0.5)` |
| OKLAB | `oklab(59% 0.1 0.1)`, `oklab(59% 0.1 0.1 / 0.5)` |
| OKLCH | `oklch(60% 0.15 50)`, `oklch(60% 0.15 50 / 0.5)` |

Alpha is specified with `/ value` suffix (modern CSS syntax) or via legacy `rgba()`/`hsla()` notation. Colors with alpha are composited over white before contrast calculation.

## Shell Quoting

Always single-quote color arguments:

- `#` is treated as a comment character in some shell contexts
- Parentheses in functional colors (`rgb()`, `hsl()`, etc.) need quoting
- Spaces inside functional notation need quoting

```bash
# Correct
ccr '#333' '#fff'
ccr 'rgb(0, 0, 0)' 'hsl(0 0% 100%)'
ccr 'oklch(60% 0.15 50)' 'white'

# Wrong — shell may interpret # as comment or () as subshell
ccr #333 #fff
ccr rgb(0, 0, 0) hsl(0 0% 100%)
```

## Error Handling

Errors are printed to stderr with format-specific diagnostic hints:

```bash
ccr 'not-a-color' '#fff'
# stderr: Error: Invalid color: "not-a-color"
#           Supported formats: #hex, named colors (red, blue, ...), rgb(), hsl(), ...
# exit code: 2

ccr '#gg0000' '#fff'
# stderr: Error: Invalid color: "#gg0000"
#           Hex colors use characters 0-9 and a-f. Example: #ff0000
# exit code: 2
```

With `--json`, errors are still printed to stderr as plain text (not JSON).
