# Components

## Top bar

- Logo on the left, nav on the right: a "Contact" link (display italic 16px, `--yk-text-2`) and a theme toggle (an 18px sun or moon line icon).
- Padding-top is 18px. The logo is 44px tall and nudged 6px down.
- Over the hero, the background is `--yk-surface-hero`. After the hero, it's the page color at about 88% opacity, with a .25s background transition.

## Hero

The order is: name (display 30pt), a 36px hairline rule (`--yk-rule`), the tagline (display italic 11.5pt), a one-sentence summary (Inter 8.3pt, about 2.1in wide), then the buttons.

- The portrait sits on the right. The text and buttons sit on the left over the same flat surface, as on desktop.
- On phones, the text column is about 43vw. The portrait is anchored bottom right so the top of the hair reaches about the second line of the name, and the right shoulder is never cut.

## Buttons

- Primary is filled: `--yk-btn-pri-bg` with `--yk-btn-pri-fg`. Secondary is an outline: transparent with a 1px `--yk-border`.
- Inter 500 8.6pt, padding 7px 13px, radius 7px, 8px gap. Hover is opacity .75.
- On phones, the hero buttons become 38×34 icon buttons (mail, LinkedIn, download arrow) with the same radius. Keep the text in a visually hidden span and set an `aria-label`.

## Section label

Inter 6.8pt, uppercase, tracking .22em, `--yk-label`, padding 12px 0, and a 1px `--yk-line` underneath.

## Experience list

- **Company row:** company in display italic 15pt on the left, dates in display 9pt on the right (baseline aligned). The location line goes under it in 7.6pt `--yk-text-4`.
- **Role:** Inter 600 9.6pt.
- **Items:** a bold title (Inter 500, `--yk-text`) then a short description (`--yk-text-3`), with 4px between items.
- Each company ends with a 1px `--yk-line` divider.

## Prologue

- The first paragraph has an italic drop cap.
- Add one pull quote in display roman 12.5pt.
- Body text is 9pt with line-height 1.65.

## Contact block ("Say hello.")

- A display italic 30pt heading, right-aligned on desktop and left-aligned on phones.
- Under it, an icon list (email, phone, phone, LinkedIn). Each row has a 12px line icon and the text, right-aligned, with a 1px vertical rule on the right.
