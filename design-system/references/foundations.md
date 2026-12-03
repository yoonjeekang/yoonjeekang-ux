# Foundations

## Color

The palette is monochrome only. Light mode uses neutral grays and dark mode uses slightly cool grays.

| Token | Light | Dark | Use |
|---|---|---|---|
| `--yk-bg` | #ffffff | #0b0b0b | page |
| `--yk-surface-hero` | #dddddd | #2c2d2f | hero band and the top bar over it |
| `--yk-ink` | #141414 | #f1f3f6 | display text on the hero |
| `--yk-text` | #1c1d20 | #f1f3f6 | headings, strong text |
| `--yk-text-2` | #4a4a4a | #c9ccd2 | tagline, nav, hero summary |
| `--yk-text-3` | #555555 | #a3a8b2 | list and body text |
| `--yk-text-4` | #777777 | #737985 | location, meta |
| `--yk-label` | #888888 | #737985 | uppercase section labels |
| `--yk-line` | #e4e4e4 | #3a3f48 | dividers |
| `--yk-border` | #c4c7cd | #7a7d84 | outline button border |
| `--yk-btn-pri-bg / -fg` | #14161a / #f7f7f5 | #f1f3f6 / #000 | primary button |

The hero surface must be the exact value of the photo background. If the photo changes, re-measure it and update the token. The two must render as the same pixel value.

## Typography

- **Display:** Source Serif 4, italic, weight 400, letter-spacing -0.01em. Use it for the name, section headings like company names, "Say hello.", drop caps, the top bar links and the Work project menu.
- **Body:** Inter 400, 500 for emphasis, 600 for small headings.
- **Google Fonts:** `family=Source+Serif+4:ital,opsz,wght@0,8..60,400;1,8..60,400&family=Inter:wght@400;500;600`

| Role | Font | Size | Notes |
|---|---|---|---|
| Name / big heading | display | 30pt (26–30pt on phones) | line-height 1.1. On phones, break the name onto two lines. |
| Company / h3 | display | 15pt (17pt on phones) | |
| Tagline | display | 11.5pt | `--yk-text-2` |
| Pull quote | display, roman | 12.5pt | line-height 1.4 |
| Drop cap | display | 47pt | first letter of the prologue |
| Body | Inter | 9pt (10.5pt on phones) | line-height 1.65 |
| Small / summary | Inter | 8.3pt (9.5pt on phones) | line-height 1.55 |
| Role title / h4 | Inter 600 | 9.6pt | |
| Label | Inter, uppercase | 6.8pt | tracking .22em |

## Layout

- One centered column, 8.5in (816px) wide, with 0.85in side margins on desktop. It follows a 12-column grid with 0.2in gutters.
- The hero band is full-bleed. Its color continues to the window edges on both sides, and the content stays in the column.
- The top bar sits over the hero in the hero color. Once it scrolls past the hero, it switches to the page color with a slight translucency.
- Phones and tablets are under 840px (Material 3 compact and medium), with a 16px margin under 600px and 24px from 600px. Text sits on the left (about 43vw) and the portrait is anchored bottom right, never cropped at the shoulder.

## Spacing (based on Material Design 3)

- **Base unit:** 4dp. Most spacing follows the 8dp rhythm, and 4dp is for tight pairs such as an icon and its label.
- **Scale (`--yk-space-*`):** 0, 4, 8, 12, 16, 20, 24, 32, 40, 48, 64, 80 and 96px.

Typical uses:

| Use | Value |
|---|---|
| Icon and label, rule offsets | 4 |
| Button gap, list item gap | 8 |
| Label padding, rule margin | 12 |
| Default gap inside a block | 16 |
| Gap between blocks in a section | 24 |
| Section gap (compact / expanded) | 48 / 64 |
| Closing "Say hello." block | 96 |

**Window size classes (M3):**

| Class | Width | Side margin |
|---|---|---|
| Compact | under 600px | 16px |
| Medium | 600 to 839px | 24px |
| Expanded | 840px and up | 24px minimum; the content column is 816px with 0.85in inner margins |

- The pane spacer is 24px. Interactive targets are at least 48×48px (an icon button can look 38×34, but its hit area should reach 48px).
- Use spacing to separate sections. Don't add boxes.
