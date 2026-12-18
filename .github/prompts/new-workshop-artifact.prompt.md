---
mode: agent
description: Create an interactive workshop artifact from masterprompt.md based on the workshop skeleton
---
Create a new workshop artifact as a single HTML file in `artifacts/`, named after the topic.

1. Read `masterprompt.md` and all instruction files. If placeholders remain, stop and list what is missing.
2. Copy `templates/workshop_skeleton.html` as the base. Keep shell, modal, theme and mode-switch mechanics; replace ONLY the data model (departments, phases, steps, gateways, touchpoints, handoffs, outputs) and add the views requested in the master prompt (Executive, Detail, BPMN swimlanes, RACI, Connections).
3. Department colors are assigned once in the data model and used consistently in every view; each view gets a legend.
4. Update the changelog comment block ([1.0.0]) and record assumptions there.
5. Verify: mode switch, drilldown modal (click, Escape), light/dark toggle, print with all views expanded, reduced-motion.
