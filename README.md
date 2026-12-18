# Standalone HTML Deliverables Template

GitHub template repository for single-file HTML presentations and workshop artifacts with GitHub Copilot.

## Usage
1. "Use this template" → new repo per engagement (or keep one repo with `decks/` and `artifacts/`).
2. Fill `masterprompt.md` (type, purpose, core message, brand, slide plan or data-model content).
3. In Copilot Chat (agent mode): run `/new-deck` or `/new-workshop-artifact`.
4. Iterations: describe the change in chat; the changelog comment block in the file keeps history.

## How Copilot is configured
- `.github/copilot-instructions.md` — hard rules, always in context.
- `.github/instructions/*.instructions.md` — deck spec, artifact spec, design tokens (auto-attached for *.html).
- `.github/prompts/*.prompt.md` — `/new-deck`, `/new-workshop-artifact`.
- `templates/` — runnable skeletons whose engines Copilot reuses.
