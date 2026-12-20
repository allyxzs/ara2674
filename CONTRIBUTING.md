# Contributing to ARA 2674 — Landscape Guide · Clouds

Thanks for helping this small earth & climate agent grow. ARA 2674 is a local-first, trilingual (EN/PT/ES) Landscape Guide for the Clouds theme: reading valley fog, slope cumulus and ridge lenticulars as the landscape made visible in the sky, for visitors who deserve both a good story and a safe route.

## Principles

- **Local-first, always.** The agent must work offline from a single `index.html`: no account, no server, no tracking, no required network calls. It has to open at a trailhead with no signal. Favourites, notes and quiz scores stay in the visitor's browser storage.
- **i18n parity.** Every user-facing string exists in English, Portuguese and Spanish with the same meaning. Adding a fact, quiz question or UI label in one language means adding it in all three in the same change.
- **READMEs move together.** When behaviour changes, update `README.md`, `README.pt-BR.md` and `README.es.md` in the same commit or pull request.
- **Guide-grade safety.** Interpretation content must never overpromise: clouds suggest, forecasts and warnings decide. Lightning, fog navigation and exposed-terrain guidance stays conservative and explicit.
- **No build step.** Plain HTML, CSS and JavaScript only. No dependencies, no bundler, no framework. If a change needs a build to run, it does not belong here.

## Before you commit

1. Open `index.html` in a browser and click through the agent.
2. Switch between EN, PT and ES and confirm every screen is fully translated.
3. Run the test suite:

   ```sh
   node tests/run.mjs
   ```

4. Confirm `docs/banner.svg` still renders and matches the agent's name and theme.
5. Keep commits small and specific: one logical change per commit, with a message that says what changed.

## Content changes

- Long-form guidance lives in `docs/guide.md`; worked examples live in `examples/scenarios.md`. Keep both trilingual: detailed English, substantial Portuguese and Spanish, never a stub.
- Cloud facts should be checkable against standard references (WMO cloud genera and species) and written for a curious non-specialist standing outdoors.
- Record user-visible changes in `CHANGELOG.md`.

## Pull requests

Describe what changed, how you tested it (`node tests/run.mjs` output), and list any new i18n strings in EN/PT/ES. CI runs the same test suite on every push and pull request, and the Pages workflow publishes `main` — a green CI and a working Pages deploy are part of done.
