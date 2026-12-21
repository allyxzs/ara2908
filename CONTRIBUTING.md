# Contributing to ARA 2908 — Everyday Guide · Garden

Thanks for helping this local-first, trilingual everyday garden guide grow.

## Ground rules
- **Local-first:** no accounts, tracking or network calls for core features. Routines, harvest lists and notes stay on the device.
- **i18n parity:** every user-facing string exists in EN, PT-BR and ES across `README.md`, `README.pt-BR.md`, `README.es.md` and `docs/guide.md`.
- **Everyday focus:** morning rounds, weather-based watering, harvest-to-meal planning and small daily fixes.

## Develop and test
1. Open `index.html` directly; there is no build step.
2. Run before committing:

   ```bash
   node tests/run.mjs
   ```

3. CI runs the same command on Node 20 for every push and pull request.

## Pull requests
- Small, descriptive commits; update `CHANGELOG.md` for user-visible changes.
- Test narrow (phone) and wide layouts; screenshots welcome.
- Never commit personal data: real routines, addresses or household schedules.
