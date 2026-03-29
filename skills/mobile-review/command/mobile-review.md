---
description: Review web UI files for mobile/touch usability issues. Use after implementing or modifying UI components to catch mobile problems before they ship.
---

Review web UI files for mobile usability issues using the mobile-review checklist.

## Workflow

### Step 1: Determine review scope

Analyze $ARGUMENTS to determine what to review:

- **Explicit file paths** → review those files
- **"changed" or "diff"** → review files changed since the base branch (`git diff --name-only main...HEAD -- '*.svelte' '*.css' '*.html'`)
- **No arguments / "all"** → review all UI files in `src/`

Collect the list of files to review. Filter to only UI-relevant extensions: `.svelte`, `.html`, `.css`, `.ts`, `.tsx`, `.jsx`, `.vue` files that contain DOM or style logic.

### Step 2: Read the checklist

Read `references/checklist.md` for the detailed search patterns for each category.

### Step 3: Run checklist checks

For each checklist category, search the scoped files using the patterns from the checklist. Use Grep and Read tools to examine matches.

For each finding, record:
- **Category** (1-7)
- **File and line**
- **Issue description**
- **Suggested fix**

Skip categories that are clearly not applicable to the scoped files (e.g., skip "Safe area" if no edge-positioned elements exist).

### Step 4: Additional observations

After completing the checklist, review the scoped files once more for mobile usability issues that fall outside the 7 categories. Use your own knowledge of mobile web best practices. Common examples:

- **Hover-dependent UI**: `:hover` tooltips, dropdowns, or menus with no touch alternative
- **iOS auto-zoom**: `<input>` with `font-size` below 16px triggers automatic page zoom on iOS Safari
- **Missing accessible labels**: Icon-only buttons without `aria-label`
- **Horizontal overflow**: Fixed-width elements wider than mobile viewport
- **`touch-action`**: Missing `touch-action` on custom gesture areas

Only report issues with **clear negative impact** on mobile users. Do not flag general code quality improvements, performance optimizations, or nice-to-haves that are unrelated to mobile usability.

### Step 5: Report findings

```text
=== Mobile Usability Review ===

Scope: <file list or "N files changed since main">

### Findings

| # | Category | File:Line | Issue | Suggested Fix |
|---|----------|-----------|-------|---------------|
| 1 | ...      | ...       | ...   | ...           |

### Additional Observations

| # | File:Line | Issue | Suggested Fix |
|---|-----------|-------|---------------|
| 1 | ...       | ...   | ...           |

(If no additional observations: "No additional issues found beyond the checklist.")

### Summary
- <N> checklist issues + <M> additional observations across <K> files
- <high/medium/low severity breakdown>

### No Issues (checked)
- <list categories that were checked and passed>
```

If no issues are found:

```text
=== Mobile Usability Review ===

Scope: <file list or "N files changed since main">

No mobile usability issues found. All <N> checklist categories passed, no additional observations.
```

<user-request>
$ARGUMENTS
</user-request>
