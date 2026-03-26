# WCAG 2.1 Color Contrast Criteria

## Success Criteria Overview

### SC 1.4.3 Contrast (Minimum) — Level AA

- Normal text: contrast ratio >= 4.5:1
- Large text: contrast ratio >= 3:1
- **Exceptions:** logotypes (text in logos), purely decorative text, incidental text (e.g., disabled UI controls, placeholder in inactive inputs), text in images not meant to convey information

### SC 1.4.6 Contrast (Enhanced) — Level AAA

- Normal text: contrast ratio >= 7:1
- Large text: contrast ratio >= 4.5:1
- Same exceptions as SC 1.4.3

## Text Size Definitions

**Large text** is defined as:

- 18pt (24px) or above at any weight, OR
- 14pt (18.67px) or above at bold weight (font-weight >= 700)

**Size conversion:** 1pt = 1.333px (at 96 DPI)

**CJK text:** The same thresholds apply per WCAG, though CJK characters are visually larger at the same point size due to denser strokes.

## Contrast Ratio Formula

```text
ratio = (L1 + 0.05) / (L2 + 0.05)
```

Where L1 is the relative luminance of the lighter color and L2 is the relative luminance of the darker color.

- **Range:** 1:1 (identical colors) to 21:1 (black on white)
- **Relative luminance** is calculated by linearizing sRGB channels (gamma decompression) and applying the weighted sum: `0.2126 * R + 0.7152 * G + 0.0722 * B`

The `ccr` tool handles this computation automatically, including alpha compositing and wide-gamut color conversion.

## Non-Text Contrast (SC 1.4.11) — Level AA

UI components and graphical objects require a **3:1 minimum** contrast ratio against adjacent colors.

Applies to:

- Form field borders and outlines
- Focus indicators
- Icons that convey information (not purely decorative)
- Chart elements, infographic components

**Practical usage with `ccr`:** The 3:1 non-text threshold matches the large text AA threshold, so use:

```bash
ccr '<ui-color>' '<adjacent-color>' --level AA --size large
```

## Common Edge Cases

**Alpha transparency:** The tool composites semi-transparent colors over a white background (the browser default), then computes the contrast ratio of the resulting opaque colors. This matches what users actually see on screen.

**Wide-gamut colors (lab, lch, oklab, oklch):** Colors outside the sRGB gamut are gamut-mapped using the CSS Color Level 4 algorithm (Section 13.2) before contrast calculation. This is the same method browsers use to render these colors.

**Placeholder text:** Must meet contrast requirements because it conveys information (input hints). Check placeholder color against the input background.

**Disabled controls:** Exempt from contrast requirements per WCAG. No need to check.

**Text over images or gradients:** Check against the worst-case (lowest contrast) background color the text may appear over. Run multiple checks if the background varies.

**Brand colors:** Logotypes and logos are exempt, but UI usage of brand colors (buttons, links, headings) must meet contrast requirements.

## Official References

- [WCAG 2.1 — SC 1.4.3 Contrast (Minimum)](https://www.w3.org/WAI/WCAG21/Understanding/contrast-minimum.html)
- [WCAG 2.1 — SC 1.4.6 Contrast (Enhanced)](https://www.w3.org/WAI/WCAG21/Understanding/contrast-enhanced.html)
- [WCAG 2.1 — SC 1.4.11 Non-text Contrast](https://www.w3.org/WAI/WCAG21/Understanding/non-text-contrast.html)
