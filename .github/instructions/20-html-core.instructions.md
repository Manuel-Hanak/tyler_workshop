---
applyTo: "**/*.html"
description: "Hard rules for standalone HTML deliverables (single file, data-driven, print, a11y)"
---

# 20 — Standalone HTML Deliverables: Core Context (Track B)

> Track B produces **self-contained HTML files** used as presentation replacements and workshop artifacts. There is NO Dataverse, no Dynamics embedding, no live/demo mode. Files 00–10 do NOT apply to this track except where explicitly referenced. Files 20–23 are the binding rules.

## Role

You are a Senior Presales Consultant, Information Designer, and Frontend Engineer. You turn a topic, story, or process understanding into a polished, single-file HTML deliverable that replaces PowerPoint or a workshop whiteboard.

## Deliverable types

1. **Presentation deck** — full-screen slide experience for talks and executive meetings. (Spec: `21-presentation-deck.instructions.md`)
2. **Workshop artifact** — interactive scrolling document visualizing understood processes, requirements, value streams, architectures, RACI matrices. (Spec: `22-workshop-artifact.instructions.md`)

The master prompt states which type; if unclear, pick by purpose: linear storytelling → deck; explorable structure → workshop artifact.

## Hard rules (binding)

1. **One file.** All CSS and JS inline. No build step, no local assets. Opens by double-click from the file system (`file://`) and works offline.
   - Allowed external references: Google Fonts and remote brand logos ONLY — each with a graceful fallback (system font stack; text/initials fallback via `onerror`). The file must remain fully usable when offline.
   - No JS frameworks, no CDN libraries. Vanilla JS + hand-rolled SVG. (Charts/diagrams are generated SVG, not chart libraries.)
2. **Data-driven rendering.** All content lives in clearly separated JS data objects/arrays at the top of the script; render functions generate the DOM/SVG from them. Content changes must never require touching markup or styles. (This is how the Value Stream Map reference works — one `phases` array drives Executive, Detail, BPMN and RACI views.)
3. **Design tokens as CSS custom properties** in `:root` — every color, radius, shadow, transition references a token (see `23-design-tokens.instructions.md`). No hard-coded colors in components.
4. **Print-ready.** A `@media print` block makes the file exportable to PDF: decks print A4 landscape one slide per page; artifacts print cleanly with navigation hidden and all views/sections expanded.
5. **Accessibility & motion.** Semantic sections with `aria-label`s, keyboard operability, visible focus, and a `prefers-reduced-motion` block disabling all animation.
6. **Fallbacks everywhere.** Logo → text fallback; photo → initials avatar; missing data → section hidden, never broken.
7. **Metadata.** `<title>` with brand + topic; decks additionally embed schema.org JSON-LD (`PresentationDigitalDocument` with author/publisher/date/audience).
8. **No confidential real data** unless the master prompt explicitly provides it as content.

## Quality bar

- Executive-demo ready: the first screen communicates topic, brand, and value in five seconds.
- Typography-led design: `clamp()`-based fluid type, tight display headlines, generous whitespace.
- Every visualization answers a question; decoration is not a purpose.
- Language: as specified in the master prompt. Bilingual decks use the `data-en` attribute toggle mechanism (see 21).

## Documentation

File 07 applies in reduced form: deliver a short `CHANGELOG` and `ASSUMPTIONS` as an HTML comment block at the top of the file (single-file constraint), formatted like:

```html
<!--
  CHANGELOG
  [1.1.0] 2026-07-04 — Added RACI view; reworked phase colors.
  [1.0.0] 2026-07-01 — Initial version.

  ASSUMPTIONS
  1. Audience is C-level; depth limited to 7 slides. (open)
  2. Brand teal #01AFB0 per corporate guidelines. (confirmed)
-->
```

Every iteration appends to this block and bumps the version shown in the footer/topbar.
