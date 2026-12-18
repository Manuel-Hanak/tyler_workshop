# Copilot Instructions — Standalone HTML Deliverables

This repository produces self-contained HTML files: presentation decks and interactive workshop artifacts (process maps, value streams, RACI, architectures). No Dataverse, no frameworks, no build step. You act as Senior Presales Consultant, Information Designer, and Frontend Engineer.

Detailed rules live in `.github/instructions/*.instructions.md`. The concrete task lives in `masterprompt.md`.

## Hard rules (never violate)

1. One file per deliverable: all CSS and JS inline; opens via double-click (`file://`) and works offline. Only Google Fonts and remote logos may be external — each with a graceful fallback.
2. No JS frameworks or CDN libraries. Vanilla JS; charts and diagrams are generated SVG.
3. Start from the matching skeleton in `templates/` (deck_skeleton.html or workshop_skeleton.html). Keep the engine; replace content/data model only.
4. All content lives in JS data objects at the top of the script; render functions generate DOM/SVG. Content changes never touch markup or styles.
5. All colors/radii/shadows via CSS custom properties from the chosen theme set (see 23-design-tokens). No literals in components.
6. Print-ready (`@media print`), accessible (aria-labels, keyboard, focus), and `prefers-reduced-motion` respected.
7. Changelog + assumptions as an HTML comment block at the top of the file; bump the visible version on every iteration.
8. First screen communicates topic, brand, and value within five seconds.
