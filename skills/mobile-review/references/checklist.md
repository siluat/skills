# Mobile Usability Checklist — Detailed Patterns

Each category lists grep/glob patterns to search for issues, what constitutes a finding, and how to fix it.

## Category 1: Input accessibility

### Search patterns

```text
# Find all input elements
<input

# Check for missing inputmode
# A finding is an <input> that does NOT have an inputmode attribute
```

### Rules

| Input purpose | Expected `inputmode` | Notes |
|---------------|---------------------|-------|
| Integer (count, size, dimensions) | `numeric` | No decimal point key |
| Decimal (price, measurement) | `decimal` | Includes decimal point |
| Email address | `email` | @ key prominent |
| Phone number | `tel` | Phone-style keypad |
| URL | `url` | / and . keys prominent |
| Search query | `search` | Shows search/return key |
| Hex color, general text | `text` (default) | No `inputmode` needed, but consider `pattern` attribute |

### Not a finding

- `<input type="checkbox">`, `<input type="radio">`, `<input type="range">`, `<input type="file">`, `<input type="color">` — non-text inputs, no virtual keyboard
- `<input type="hidden">` — not interactive
- `<input>` with `inputmode` already set

---

## Category 2: Touch targets

### Search patterns

```text
# Find interactive element styles
button, [role="button"], a, input, select, textarea

# Check CSS dimensions — look for values below 44px
width: <value>px    (if < 44)
height: <value>px   (if < 44)
min-width: <value>px
min-height: <value>px
padding: <value>    (check if total clickable area reaches 44px)
```

### Rules

- Minimum touch target: **44x44px** (Apple HIG) / **48x48dp** (Material Design)
- This skill uses 44px as the threshold
- Measure the **total interactive area**, including padding — a 32x32px icon with 6px padding on each side = 44x44px total, which passes
- Adjacent interactive elements should have at least 8px gap to prevent mis-taps

### Common fixes

- Increase `min-width` / `min-height` to 44px
- Add transparent padding to expand hit area without changing visual size
- Use `::before`/`::after` pseudo-elements with expanded dimensions for hit area

### Not a finding

- Elements that are desktop-only and hidden on mobile via media queries
- Non-interactive elements (labels, static text, decorative icons)

---

## Category 3: Responsive layout

### Search patterns

```text
# Find layout declarations
position: absolute
position: fixed
display: grid
display: flex
grid-template-columns
grid-template-rows

# Check for media queries in the same file
@media
@container
```

### Rules

- Files with layout code (absolute/fixed positioning, grid, flex) should have corresponding responsive adjustments
- New layout code without any `@media` or `@container` queries is a potential finding
- Check for hardcoded pixel values that don't adapt to viewport size

### Not a finding

- Components that are intentionally fixed-size (icons, badges)
- Internal layout within a component that is itself responsive
- Files that are part of a desktop-only UI

---

## Category 4: Safe area

### Search patterns

```text
# Find elements positioned at screen edges
top: 0
bottom: 0
left: 0
right: 0
inset: 0

# Also check for small fixed values at edges
position: fixed
position: absolute   (when used for full-screen layout)

# Check for safe area usage
env(safe-area-inset-top)
env(safe-area-inset-bottom)
env(safe-area-inset-left)
env(safe-area-inset-right)
```

### Rules

- Elements positioned at screen edges (especially top and bottom) on a full-screen layout should use `env(safe-area-inset-*)` to avoid notch/home indicator overlap
- Prerequisite: the HTML must include `<meta name="viewport" content="viewport-fit=cover">`
- Use `max()` or `calc()` to combine desired spacing with safe area: `bottom: max(16px, env(safe-area-inset-bottom))`

### Not a finding

- Elements inside scrollable containers (scroll handles safe area naturally)
- Elements not at screen edges
- Desktop-only layouts

---

## Category 5: Touch interactions

### Search patterns

```text
# Find keyboard modifier dependencies
event.shiftKey
event.altKey
event.ctrlKey
event.metaKey
shiftKey
altKey
ctrlKey
metaKey

# Also check for keyboard-only shortcuts
addEventListener('keydown'
addEventListener('keyup'
onkeydown
onkeyup
```

### Rules

- If a feature depends on a keyboard modifier (Shift, Alt, Ctrl, Meta), there should be a touch-accessible alternative (toolbar toggle, gesture, long-press menu)
- Keyboard shortcuts are fine as **accelerators** — the finding is when the feature is **only** accessible via keyboard
- Check if the same feature has a corresponding UI button or touch gesture

### Not a finding

- Keyboard shortcuts that duplicate functionality already available via UI buttons
- Keyboard navigation (Tab, Enter, Escape) for accessibility — these are expected
- Input field keyboard handlers (Enter to submit, Escape to cancel)

---

## Category 6: Virtual keyboard

### Search patterns

```text
# Find input fields
<input
<textarea

# Check if they are inside or near fixed/absolute containers
position: fixed
position: absolute
```

### Rules

- When a virtual keyboard opens, the browser viewport shrinks. Fixed/absolute elements may overlap the input or jump unexpectedly
- Input fields in `position: fixed` containers are the highest risk
- Consider using `visualViewport` API to detect and respond to keyboard appearance

### Not a finding

- Input fields in normal document flow (scroll handles keyboard naturally)
- Input fields in scrollable containers

---

## Category 7: Pointer events

### Search patterns

```text
# Find mouse-specific event handlers
onmousedown
onmouseup
onmousemove
onmouseenter
onmouseleave
onmouseover
onmouseout
addEventListener('mousedown'
addEventListener('mouseup'
addEventListener('mousemove'
addEventListener('mouseenter'
addEventListener('mouseleave'
addEventListener('mouseover'
addEventListener('mouseout'
```

### Rules

- Mouse events only fire for mouse input, not touch or stylus
- Replace with Pointer Events: `pointerdown`, `pointerup`, `pointermove`, `pointerenter`, `pointerleave`, `pointerover`, `pointerout`
- Pointer Events unify mouse, touch, and stylus — one handler covers all input types
- `click` events are fine — they fire for both mouse and touch

### Not a finding

- `onclick` / `click` event handlers (these work with touch)
- `onwheel` / `wheel` event handlers (these are separate from pointer input)
- Mouse events used alongside equivalent pointer events (progressive enhancement)
- Mouse events in desktop-only code paths
