---
applyTo: "**/*workshop*.html,**/*map*.html,artifacts/**"
description: "Workshop artifact spec: topbar, views, theme, modal, SVG"
---

# 22 — Workshop Artifact Spec (Track B)

Interactive single-file documents that visualize understood processes, requirements, value streams, org responsibilities, or architectures — used to validate understanding in workshops. Extracted from the approved reference (`templates/workshop_skeleton.html` is the runnable starting point).

## Shell (mandatory)

- **Sticky glass topbar** (backdrop-blur): logo on white chip + gradient divider + title/subtitle, spacer, controls.
- **Segmented mode switch** in the topbar: one pill button per view (e.g. `Executive · Department Detail · BPMN 2.0 · RACI`). Views are `<section class="view">`, exactly one `.active`, fade-in on switch.
- **Theme toggle** (icon button): light/dark via `data-theme` attribute on `<html>`; ALL colors are CSS custom properties overridden per theme. Default theme per master prompt (workshops on projectors → light).
- Optional icon buttons: print, expand/collapse all.

## View architecture (the core pattern)

One central data model drives every view:

```js
const phases = [
  { num: 1, id: "lead", name: "Lead & Qualification", owner: "sales",
    color: "var(--accent-cyan)", summary: "…",
    steps: [ { label: "…", dept: "sales", ai: true }, … ],
    gateways: [ { label: "Qualified?", yes: "…", no: "…" } ],
    customer: ["…"], handoffs: [{ to: "presales", what: "…" }], outputs: ["…"] },
  …
];
```

Render functions (`renderExec()`, `renderDetail()`, `renderBPMN()`, `renderRACI()`, …) generate all DOM/SVG from this model at init. Adding a phase or step means editing ONE array — every view updates. This is the defining quality of a workshop artifact: the reviewed content exists exactly once.

## Standard views (pick 2–5 per artifact)

1. **Executive landscape** — phase cards in a responsive grid, left accent border in phase color, count badges, click → detail modal.
2. **Department/step detail** — per phase: step lists with department dots, gateway badges (amber), output badges (green), handoff arrows.
3. **BPMN 2.0 swimlanes** — generated SVG: horizontal lanes per department (+ customer lane), rounded task nodes in department color (fill-opacity ~0.15 + solid stroke), diamond gateways with label above, start/end circles, dashed alternative paths, small "AI" chip on AI-supported tasks, phase labels on top, legend below. Horizontal scroll allowed; fixed coordinate system with text-wrap helper.
4. **RACI matrix** — sticky first column, department columns, R/A/C/I chips in semantic colors, legend.
5. **Connection/overlay views** — e.g. mapping a secondary stream to the primary one with SVG connector curves; connectors clickable → explanation modal.

## Drilldown modal (mandatory when views summarize)

Overlay (click outside or ✕ closes, Escape closes) with title + owner badge, body composed of labeled sections: Summary · Steps · Decision Gateways · Customer Touchpoints · Handovers · Outputs. Sections render only when data exists.

## Visual language

- Glass cards: translucent card background, 1px subtle indigo border, top 1px gradient hairline, radius-lg, backdrop-blur.
- Department color coding is sacred: each department/role has ONE accent color used consistently across all views, dots, lanes, and chips. Legend visible in every view that uses them.
- Badges: uppercase micro-labels with 0.15-opacity background + 0.3-opacity border in their accent color (gateway=amber, output=green, AI=teal).
- Page background: deep base + two faint radial accent gradients, `background-attachment: fixed`.
- Headings may use a subtle text gradient (primary → cyan); body text never.

## Print

Navigation and theme toggle hidden; all views rendered sequentially with view headings; light theme forced; SVG stages scaled to page width.
