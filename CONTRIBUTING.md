# Contributing to ARA 2830 — Historian · Coins

Thank you for helping this local-first, trilingual (EN/PT/ES) history and heritage agent grow.

## Principles
- **Local-first:** `index.html` must keep working offline in a browser, with no account, server, tracking or required network calls. User notes stay on the device unless the user exports them.
- **i18n parity:** every user-facing string, prompt and document change must land in English, Portuguese and Spanish together. Keep `README.md`, `README.pt-BR.md` and `README.es.md` structurally aligned, and mirror guide/scenario updates across EN/PT/ES sections.
- **Evidence first:** coin identifications should separate observation (legend, metal, weight, type) from interpretation, cite catalogue references where possible, and mark uncertain attributions honestly.
- **Accessibility:** keep semantic HTML, keyboard navigation, visible focus and sufficient contrast when editing the page.

## Development
1. Open `index.html` directly in a browser to try changes — there is no build step.
2. Run the test suite before committing:

   ```bash
   node tests/run.mjs
   ```

   It verifies that required files exist, READMEs keep i18n parity, and the page references the banner and test assets correctly.
3. Keep commits small and descriptive, one logical change per commit.

## Content contributions
New coin examples should include period, issuing authority, mint if known, metal/denomination, a transcription of the legend, and a note on circulation or hoard context. Never present invented prices, provenance or find-spots as fact. Photographs, when added, must be your own or openly licensed, showing both sides at the same scale.

## Pull requests
Describe what changed, which languages were updated, and paste the `node tests/run.mjs` result. CI runs the same command on every push and pull request.
