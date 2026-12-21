# Contributing to ARA 2992 · Home Chronicler

Thanks for helping the Home Chronicler keep Home Parties memories warm and accurate.

## Principles
- **Local-first:** no accounts, tracking or network calls for user data. Names, photo notes and addresses stay in the browser unless exported by the user.
- **Trilingual parity (i18n):** every user-facing string in English, Portuguese (pt-BR) and Spanish, same meaning and tone, in the same change. Keep the three READMEs in parity.
- **Chronicler quality:** prompts should capture people, food, atmosphere and follow-ups; always respect photo consent, especially for children.

## Before you commit
```sh
node tests/run.mjs
```
All checks must pass; update test expectations in the same commit when structure changes.

## Changes
- Small, descriptive commits. Update `docs/guide.md`, `examples/scenarios.md` (EN with PT/ES summaries) and `CHANGELOG.md` when behavior changes.
- No dependencies, build steps or external fonts; `index.html` opens directly from disk.
- Accessibility: text alternatives, color never the only signal, full keyboard use in all three languages.
