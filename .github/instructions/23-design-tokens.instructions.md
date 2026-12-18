---
applyTo: "**/*.html"
description: "Theme 'Brand Deck' and theme 'Glass Map' token sets"
---

# 23 — HTML Track Design Tokens (binding)

Two named token sets. The master prompt picks one (default: Deck theme for presentations, Glass theme for workshop artifacts). Never mix sets in one file; never introduce colors outside the set.

## Theme "Brand Deck" (light, presentation)

```css
:root {
  --brand:        #01AFB0;   /* corporate teal — REPLACE per customer brand */
  --brand-dark:   #017A7B;
  --brand-soft:   #E6F7F7;
  --bg-page:      #FFFFFF;
  --bg-block:     #E8ECF0;   /* card/table-header background */
  --bg-block-soft:#F4F6F9;
  --text-primary: #303030;
  --text-secondary:#5A5A60;
  --hairline:     #D9DEE4;
  --success:      #2BB673;
  --ms-blue:      #2563EB;   /* Microsoft/product references */
  --ext-amber:    #E0A800;   /* extensions/warnings */
  --cta-gradient: linear-gradient(135deg, #017A7B 0%, #2563EB 63%, #6FB7FF 100%);

  --font-body:    "Inter", system-ui, -apple-system, "Segoe UI", Roboto, sans-serif;
  --font-display: "Manrope", "Inter", system-ui, sans-serif;

  --shadow-soft:  0 8px 30px rgba(48,48,48,.08);
  --shadow-card:  0 12px 40px rgba(48,48,48,.10);
  --radius-card: 16px; --radius-panel: 18px; --radius-pill: 999px;
}
```

Usage rules: gradient ONLY on the final CTA; accent color for one word per headline, eyebrows, active states, and icons; cards white or `--bg-block` with `--hairline` borders.

## Theme "Glass Map" (dark default + light variant, workshop artifacts)

```css
:root, [data-theme="dark"] {
  --bg-deep: #0a0e1a;  --bg-mid: #111827;
  --bg-card: rgba(17,24,39,.85);        --bg-card-hover: rgba(30,41,59,.95);
  --bg-glass: rgba(15,23,42,.6);        --bg-glass-light: rgba(30,41,59,.45);
  --border-subtle: rgba(99,102,241,.15);
  --border-glow:   rgba(99,102,241,.35);
  --border-bright: rgba(129,140,248,.5);
  --accent-blue:#6366f1; --accent-cyan:#22d3ee; --accent-violet:#a78bfa;
  --accent-pink:#f472b6; --accent-green:#34d399; --accent-amber:#fbbf24;
  --accent-red:#f87171;  --accent-orange:#fb923c; --accent-teal:#2dd4bf;
  --accent-gold:#eab308; --accent-muted:#94a3b8;
  --text-primary:#f1f5f9; --text-secondary:#94a3b8; --text-muted:#64748b; --text-accent:#a5b4fc;
  --glow-blue: 0 0 20px rgba(99,102,241,.30);
  --radius-sm:6px; --radius-md:10px; --radius-lg:16px; --radius-xl:20px;
  --transition-fast:.15s ease; --transition-med:.25s ease;
  --transition-slow:.4s cubic-bezier(.4,0,.2,1);
}
[data-theme="light"] {
  --bg-deep:#f4f6fb; --bg-mid:#ffffff;
  --bg-card: rgba(255,255,255,.95);     --bg-card-hover: rgba(248,250,252,.98);
  --bg-glass: rgba(241,245,249,.7);     --bg-glass-light: rgba(226,232,240,.7);
  --border-subtle: rgba(79,70,229,.18); --border-glow: rgba(79,70,229,.35);
  --border-bright: rgba(79,70,229,.5);
  --accent-blue:#4f46e5; --accent-cyan:#0891b2; --accent-violet:#7c3aed;
  --accent-pink:#db2777; --accent-green:#059669; --accent-amber:#d97706;
  --accent-red:#dc2626;  --accent-orange:#ea580c; --accent-teal:#0d9488;
  --accent-gold:#ca8a04; --accent-muted:#64748b;
  --text-primary:#0f172a; --text-secondary:#334155; --text-muted:#64748b; --text-accent:#4338ca;
  --glow-subtle: 0 0 40px rgba(79,70,229,.06);
}
```

Usage rules: every dark-theme color has a light-theme counterpart — components reference variables only, never literals, so the theme toggle is free. Department/role accents are assigned once at the top of the data model and reused everywhere.

## Shared rules (both themes)

- Fluid type: headlines `clamp(min, vw, max)`; base font-size 15px for artifacts, body 16px+ for decks.
- Uppercase micro-labels: 0.66–0.78rem, weight 600–700, letter-spacing .03–.06em.
- `::selection` tinted with the primary accent.
- Focus styles visible (2px accent outline offset 2px).
- Motion: entry animations ≤ .6s, easing `cubic-bezier(.2,.7,.2,1)`; infinite animations only for decorative pulses; everything gated by `prefers-reduced-motion`.
