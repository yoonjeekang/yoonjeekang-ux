# Components

## Top bar

- Full width: the logo sits on the left edge and the nav on the right edge (max width 1600px). Side padding is 48px on desktop, 24px under 1200px and 16px under 840px. The same on Home, Work and case studies.
- Nav: a "Work" link (display italic 16px, `--yk-text-2`, no underline even when current) and a theme toggle (an 18px sun or moon line icon).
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

## Work showcase (work.html)

- Dark by default (`localStorage` key `yk-theme-work`). Three columns: project title on the left, media in the centre, the project menu on the right. The stage is sticky and scrolling moves through the projects one by one.
- **Title block:** display italic 40px (32px on phones), then the category line (Inter 14px, `--yk-text-3`) and the company (Inter 12px, `--yk-text-4`).
- **Media:** 16:9, radius 10px, width min(652px, 54vw). Images use `object-fit: cover`. Animated work is an MP4 (autoplay, muted, loop, playsinline), never a large GIF.

## Project menu

- A vertical list on the right edge, right aligned, with an up and a down chevron (48×48 targets).
- Items: display italic (Source Serif 4) 18px, 16px on phones, 8px vertical padding. Inactive items use `--yk-text-4`, the current item `--yk-text`.
- On phones the menu becomes one horizontally scrolling row with no chevrons.
- On a case study, the menu stays in the same place. Only the current project is lit. The others and the chevrons are dimmed to opacity `--yk-dim` (.35) and come back to full on hover or focus. Each item links to that project on Work (`work.html#pN`).

## Case study (e.g. wavve-golf.html)

- Same three columns as Work: the title block on the left (sticky, fully lit), the content in the centre (same width as the Work media), the project menu on the right (sticky).
- Centre order: hero media (16:9, same as Work), caption, one-line lede, facts row (Role, Timeline, Platforms), intro, sections, next links. No "Say hello." block.

## Motion

- **Page change (all pages):** the old page fades out over `--yk-dur-out`, and the new page fades in over `--yk-dur-in` after a .1s delay. Opacity only: no sliding or wipe-ups.
- **Top bar:** stays still between Work and case studies. When only one page has it named (Home), it fades with the page.
- **Home to Work:** the page fades to `#0b0b0b` over .35s, then Work fades in.
- **Work to case study:** the media is a shared element (`view-transition-name`) and moves up into place over `--yk-dur-morph` with `--yk-ease-morph`. The title block and project menu stay put and cross-fade their text (.35s). Only the visible project's media carries the name.
- Respect `prefers-reduced-motion`: turn all of this off.
