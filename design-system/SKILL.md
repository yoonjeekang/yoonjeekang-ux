---
name: yk-design-system
description: Apply Yoonjee Kang's personal design system (quiet editorial, italic serif display, monochrome portrait hero, light by default with a cool-gray dark mode) to a web page, portfolio, resume or app screen.
---

# YK Design System

A quiet, editorial system for Yoonjee Kang's personal products: portfolio site, resume, case studies and small apps. It should feel like a well-set book page: one italic serif voice for display, a plain sans for reading, monochrome photography, and almost no decoration.

## Before you start

1. Read `tokens/tokens.css` (or `tokens/tokens.json`) and the files in `references/`.
2. Look at `examples/` for working markup.
3. Work in the project's existing framework. Map tokens to its theme system (CSS variables, Tailwind config, etc.) instead of adding a new styling library.
4. Make a recovery point first (a branch or commit). Change things in small, reviewable batches and keep all existing content and behavior.
5. Ask before changing dependencies, authentication, payments, stored data, or publishing.

## Principles

- **Quiet first.** Use white space, hairline dividers and type hierarchy, not boxes, shadows, gradients or color fills.
- **One display voice.** Display text is always Source Serif 4, italic, weight 400. Everything else is Inter.
- **Monochrome.** Grays only. In dark mode the grays lean slightly cool. There is no accent color; the primary button is the darkest (or lightest, in dark mode) thing on the page.
- **Seamless photography.** The portrait's background must be exactly the same value as the surface around it, so the photo has no visible edge. See `references/imagery.md`.
- **Plain, confident copy.** Write short first-person sentences. Don't use buzzwords, exclamation marks or emoji.

## Quick rules

| Need | Use |
|---|---|
| Page background | `--yk-bg` |
| Hero band and top bar over it | `--yk-surface-hero` (must equal the photo background) |
| Name / big heading | display font, 30pt, italic 400, tracking -.01em, line-height 1.1 |
| Tagline under the name | display italic 11.5pt, `--yk-text-2`, after a 36px hairline rule |
| Section label | Inter 6.8pt uppercase, tracking .22em, `--yk-label`, hairline under it |
| Body copy | Inter 9pt, line-height 1.65, max width about 5in |
| Dividers | 1px `--yk-line` |
| Buttons | Inter 500 8.6pt, padding 7px 13px, radius 7px; one primary (filled), the rest outline |
| Icon buttons (phones) | 38×34, radius 7px, 18px line icon, the label kept for screen readers |
| Icons | 16px grid line icons, stroke 1–1.1, round caps and joins, `currentColor` |
| Spacing | Material 3 4dp scale only: 4, 8, 12, 16, 20, 24, 32, 40, 48, 64, 80, 96 (`--yk-space-*`). See Spacing below |
| Mobile | Material 3 window classes: compact under 600px (16px margin), medium 600–839px (24px), expanded 840px and up |

## Spacing (Material 3, required)

Every margin, padding and gap follows Material 3's 4dp grid. Don't use values off the scale.

- **Scale only:** 0, 4, 8, 12, 16, 20, 24, 32, 40, 48, 64, 80, 96 (`--yk-space-0` to `--yk-space-12`). Values like 6, 10, 14, 18 or 30px are not allowed. Round to the nearest step.
- **Inside a component:** 4 or 8 between small parts (icon to label, list items), 12 or 16 for component padding, 24 between related blocks.
- **Between regions:** 32 or 40 between side-by-side regions (for example a list beside an image), 48 to 64 between sections, 96 at most.
- **Page margins (window classes):** compact under 600px uses 16, medium 600–839px uses 24, expanded 840px and up uses 24 or more. Gutters match the margin.
- **Touch targets:** at least 48×48 on phones, even when the visible element is smaller. Reach it with padding, not a bigger icon.
- **Exceptions:** 1px hairlines and borders, and 1–2px optical nudges for type and the logo. Note them in a comment.
- **Before shipping:** search the CSS for px values and check every margin, padding and gap against the scale.

## Dark mode

- Toggle with a `.dark` class on `<html>`. Save the choice in `localStorage` (`yk-theme`). Light is the default, and the system preference is not followed automatically.
- The hero switches to the dark portrait, which has the same crop and position as the light one so nothing moves. The surface becomes `#2c2d2f`, and the page below becomes near-black `#0b0b0b`.
- The logo is inverted to white.

## Accessibility

- Keep native elements: links stay `<a>`, actions stay `<button>`, and the theme toggle has an `aria-label` that names the next state.
- An icon-only button keeps a visually hidden text label and an `aria-label`.
- Body text contrast must be at least 4.5:1. `--yk-text-4` and `--yk-label` are for small meta text only, never for paragraphs.
- Keep focus rings visible (2px outline, offset 2px).

## Don't

- Don't add other people's or other systems' branding, links or credits. This system is Yoonjee Kang's own.
- Don't invent missing assets. If a portrait, logo or icon isn't available, ask.
- Don't add color accents, card shadows, gradients or rounded corners above 7px.
- Don't put a visible border around the hero photo or crop it in a way that shows its edge.

## Files

- `tokens/tokens.css`: CSS custom properties for light and `.dark`
- `tokens/tokens.json`: the same values for other tools
- `references/foundations.md`: color, type, layout and spacing in detail
- `references/components.md`: top bar, hero, buttons, section label, experience list, contact block
- `references/imagery.md`: portrait rules, seamless backgrounds, dark variant
- `references/logo.md`: the handwritten "yk." mark
- `examples/hero.html`: a working hero plus top bar with the theme toggle
- `assets/logo-yk.png`: the logo (transparent PNG)
