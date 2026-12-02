# YK Design System

This is Yoonjee Kang's personal design system: a quiet editorial layout with an italic serif display face, a monochrome portrait hero, and a light theme by default plus a cool-gray dark mode. It is taken from yoonjeekang.com.

## Use it with a coding tool

Paste this into Claude Code, Cursor, or a similar tool, with your project open:

> Read `design-system/SKILL.md` and its references, tokens, and examples. Apply the system across this project in reviewable batches, using the project's existing framework and native accessibility conventions. Make a recovery point first. Preserve content and functionality, test affected flows, and explain how to undo your changes. Ask before changing dependencies, authentication, payments, stored data, or publishing.

## Contents

- `SKILL.md`: rules and principles for the coding tool
- `tokens/`: `tokens.css` (CSS variables, with a `.dark` override) and `tokens.json`
- `references/`: foundations, components, imagery, logo
- `examples/hero.html`: a working top bar, hero, and theme toggle
- `assets/logo-yk.png`: the logo

## Undo

The system lives only in this folder, and nothing outside it depends on it. To remove it, delete `design-system/`.
