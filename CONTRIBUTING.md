# Contributing to ARA 2753 — Fauna Guide · Wolves

Thank you for helping improve this local-first, trilingual wolf-guiding agent.

## Principles
- **Local-first:** the page must work offline from `index.html`, with no account, tracking, analytics or network calls. Guest data stays on the user's device.
- **i18n parity:** every user-facing string exists in English, Português (pt-BR) and Español. Update all three languages in the same commit and keep the READMEs in sync.
- **Respectful guiding:** guidance must prioritise distance, silence and withdrawal over sightings, and never encourage baiting, provoking howls near dens or sharing real-time locations.

## Before you commit
1. Open `index.html` locally and check the guiding workflow in EN, PT and ES.
2. Run the test suite:

   ```sh
   node tests/run.mjs
   ```

3. Keep commits small and focused, with a clear imperative message.

## Português
Mantenha o funcionamento local e offline, a paridade EN/PT/ES e a observação respeitosa. Rode `node tests/run.mjs` antes de enviar.

## Español
Mantén el funcionamiento local y sin conexión, la paridad EN/PT/ES y la observación respetuosa. Ejecuta `node tests/run.mjs` antes de enviar.
