---
applyTo: "**/*deck*.html,decks/**"
description: "Deck engine spec: navigation, reveals, language toggle, print"
---

# 21 — Presentation Deck Spec (Track B)

Defines the deck engine and slide craft. Extracted from the approved reference implementation (`templates/deck_skeleton.html` is the runnable starting point — copy it, replace content).

## Deck engine (mandatory behavior)

- Slides are `<section class="slide">` elements, absolutely positioned, full viewport; exactly one has `.active` (opacity/transform transition ~.3s, subtle translateY).
- **Navigation:** ← → keys, Space, PageUp/PageDown, `n`/`p`, Home/End, Escape→first slide; prev/next buttons; clickable dot per slide; counter `3 / 7`.
- **Deep linking:** active slide syncs to `location.hash` (`#slide-3`) via `history.replaceState`; init reads the hash; `hashchange` is handled.
- **Staged reveals:** elements get `class="reveal d1..d5"`; on slide activation they animate in with 0.08–0.48s staggered delays. Reveal only 3–6 elements per slide; never animate body text word by word.
- **Reduced motion:** `prefers-reduced-motion: reduce` disables ALL animations/transitions and forces reveal elements visible.
- **Print:** `@page { size: A4 landscape; margin: 12mm; }`; slides become static full-width blocks, one per page (`break-after: page`); nav/brand/language chrome hidden; reveals forced visible.

## Fixed chrome

- **Brand bar** top-left: logo `<img>` with `onerror` swap to a typographic fallback.
- **Language switch** top-right (only for bilingual decks): DE/EN pill buttons; every translatable element carries `data-en="…"`; toggling swaps `innerHTML` with the stored original. HTML inside `data-en` is allowed (escaped quotes).
- **Nav bar** bottom-center: prev button · dots · counter · next button; pill buttons with brand hover.

## Slide craft

- **Structure:** eyebrow (uppercase, brand color, letter-spaced) → headline (display font, 800 weight, `clamp(34px, 5.2vw, 76px)`, one `.accent` word in brand color) → subline (secondary color).
- **Slide count:** 5–9. One idea per slide. If a slide needs a scrollbar, it is two slides.
- **Hero slide:** headline as a claim (problem → promise), speaker card (avatar with initials fallback, name, role, LinkedIn), event/date meta line, optional animated SVG motif (pulse rings) on the right.
- **Content patterns** (choose per message, all pure HTML/CSS/SVG):
  - Two-card comparison with top accent border + strengths/limits bullet columns.
  - Comparison table: fixed layout, uppercase header row on block background, zebra rows, hairline borders, rounded clipped wrapper.
  - Phase pipeline / architecture layers with chevrons or connectors.
  - Timeline with dots and staged reveal.
  - Formula/equation layout (A + B = C) for "better together" messages.
- **Closing slide:** exactly three takeaway sentences + one CTA (gradient allowed here only).
- Fluid type everywhere via `clamp()`; responsive breakpoint ~1100px collapses grids to one column and hides decorative SVG.

## Tone

Confident, concrete, no filler bullets. Eyebrows carry context ("Two worlds, one stack"), headlines carry the message, sublines carry the nuance.
