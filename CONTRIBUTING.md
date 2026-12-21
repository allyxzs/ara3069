# Contributing to ARA 3069 — Fantasy Guide · Heroes

Thanks for joining the journey. ARA 3069 is a local-first, trilingual (EN/PT/ES) dreams and fantasy agent: a single page that guides heroes through fantasy worlds — paths, companions, dangers, landmarks and the road home — with no account, no server and no network calls.

## Ground rules

- **Local-first, always.** No network requests, no analytics, no external assets. Favorites, notes and quiz scores live in `localStorage` and the page must keep working fully offline.
- **i18n parity.** Every user-facing string exists in English, Português and Español in the same commit. Never land a change in one language only; keep `README.md`, `README.pt-BR.md` and `README.es.md` in sync.
- **Stay in role.** Content should serve the Fantasy Guide: preparing heroes, choosing paths, gathering companions, reading landmarks, planning the return. Heroes is the theme; dreams and fantasy are the domain.
- **No build step.** Plain HTML, CSS and JavaScript in `index.html`. If it needs a bundler, it does not belong here.

## Before you commit

Run the test suite:

```sh
node tests/run.mjs
```

The same command runs in CI (`.github/workflows/ci.yml`) on every push and pull request. A red CI means the road is not ready.

## Making changes

1. Edit `index.html` and the three READMEs together when behavior or copy changes.
2. Update `docs/guide.md` and `examples/scenarios.md` when usage changes, keeping EN/PT/ES aligned.
3. Add a line to `CHANGELOG.md` describing the change.
4. Prefer small, specific commits — one clear change per commit, with a message that says what changed and why.

## Pull requests

Describe the use case, list the languages you touched, and confirm `node tests/run.mjs` passes locally. Screenshots in all three languages are welcome for interface changes.
