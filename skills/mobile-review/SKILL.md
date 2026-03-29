---
name: mobile-review
description: |
  Invoke this skill for any request to review, check, or fix UI code for
  mobile or touch device compatibility. Provides a specialized 7-point audit
  checklist that catches issues like undersized touch targets, missing
  safe-area-inset for notched phones, wrong or missing inputmode on inputs,
  mouse-only events that break on touch, Shift/Ctrl+click with no touch
  alternative, virtual keyboard overlap, and unresponsive layouts.
  Trigger keywords: mobile, iPhone, Android, phone, touch, tablet,
  모바일, 아이폰, 터치, 폰.
license: MIT
metadata:
  author: siluat
  version: "1.0.0"
---

# Mobile Review Skill

Systematic mobile usability review for web UI components. Scans source files against a checklist of common mobile/touch issues and reports findings with actionable suggestions.

## Scope

This skill reviews **web UI source files** (`.svelte`, `.html`, `.css`, `.ts` containing DOM/style logic) for mobile usability issues. It does not run a browser or emulator — it performs static analysis via code search and pattern matching.

## Checklist Categories

| # | Category | What it catches | Severity |
|---|----------|-----------------|----------|
| 1 | Input accessibility | Missing `inputmode` on `<input>` elements | Medium |
| 2 | Touch targets | Interactive elements smaller than 44x44px | High |
| 3 | Responsive layout | Fixed layouts without `@media` / `@container` queries | Medium |
| 4 | Safe area | Edge-positioned elements ignoring `env(safe-area-inset-*)` | Medium |
| 5 | Touch interactions | Keyboard modifier dependencies (Shift/Alt/Ctrl) without touch alternatives | High |
| 6 | Virtual keyboard | Input fields near fixed/absolute elements that may shift on keyboard open | Low |
| 7 | Pointer events | Mouse-only event handlers (`mousedown`, `mousemove`) instead of pointer events | Medium |

After completing the checklist, perform an **additional observations** pass. The checklist covers the most common issues, but mobile usability is broad — use your own knowledge to catch anything the checklist missed. Common examples include hover-dependent UI (`:hover` tooltips/dropdowns), input font-size below 16px (iOS auto-zoom), missing `aria-label` on icon-only buttons, horizontal overflow from fixed-width elements, and missing `touch-action`. Only report issues with clear negative impact on mobile users — do not flag general code quality suggestions or nice-to-haves.

## Decision Tree

```text
What do you need?
├─ Review specific files          → command/mobile-review.md (pass file paths)
├─ Review recent changes          → command/mobile-review.md (git diff mode)
├─ Full checklist details         → references/checklist.md
└─ Understand a specific category → references/checklist.md § category

Review flow:
1. Run 7 checklist categories against scoped files
2. Additional observations pass — catch issues outside the checklist
3. Report all findings in a single structured report
```

## Quick Reference

### 1. Input accessibility

```text
Pattern: <input> without inputmode attribute
Fix: Add inputmode="numeric" (integers), "decimal" (floats), "email", "tel", "url", or "search"
Note: type="number" does NOT guarantee a numeric keyboard on all mobile browsers
```

### 2. Touch targets

```text
Pattern: width/height/min-width/min-height/padding below 44px on interactive elements
Elements: <button>, <a>, <input>, [role="button"], clickable divs/spans
Fix: Increase size to 44x44px minimum, or use transparent padding to expand hit area
```

### 3. Responsive layout

```text
Pattern: New layout code (position: absolute/fixed, grid, flexbox) with no @media queries
Fix: Add breakpoints — mobile (<640px), tablet (640-1024px), desktop (>1024px)
```

### 4. Safe area

```text
Pattern: Elements at screen edges (top/bottom/left/right: 0 or small values) without env(safe-area-inset-*)
Fix: Use max(desired-value, env(safe-area-inset-*)) or padding with safe area values
Prerequisite: <meta name="viewport" content="viewport-fit=cover">
```

### 5. Touch interactions

```text
Pattern: Event handlers checking event.shiftKey, event.altKey, event.ctrlKey, event.metaKey
Fix: Provide touch-accessible UI toggle as alternative (toolbar button, long-press menu)
```

### 6. Virtual keyboard

```text
Pattern: <input>/<textarea> in or near position:fixed/absolute containers
Fix: Use visualViewport API to detect keyboard, or ensure inputs are in scrollable containers
```

### 7. Pointer events

```text
Pattern: mousedown, mouseup, mousemove, mouseenter, mouseleave event handlers
Fix: Replace with pointerdown, pointerup, pointermove, pointerenter, pointerleave
Note: Pointer Events API unifies mouse, touch, and stylus input
```

## Reference Index

| File | Purpose |
|------|---------|
| [references/checklist.md](references/checklist.md) | Detailed checklist with search patterns, examples, and fix strategies |
