---
mode: agent
description: Create a presentation deck from masterprompt.md based on the deck skeleton
---
Create a new presentation deck as a single HTML file in `decks/`, named after the topic.

1. Read `masterprompt.md` and all instruction files. If placeholders remain, stop and list what is missing.
2. Copy `templates/deck_skeleton.html` as the base. Keep the engine (navigation, reveals, language toggle, print) untouched; replace tokens, chrome, and slides per the master prompt.
3. 5–9 slides, one idea each; hero claim, content patterns per slide plan, closing slide with exactly three takeaways + one CTA.
4. Update the changelog comment block ([1.0.0]) and record assumptions there.
5. Verify: keyboard navigation, hash deep-links, DE/EN toggle (if bilingual), print to A4 landscape, reduced-motion, logo/avatar fallbacks.
