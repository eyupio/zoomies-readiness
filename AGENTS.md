# Agent guidance

Zoomies Readiness Check is a JavaScript GitHub Action (`action.yml`, Node 24)
that reads a repository's `.github/workflows` and reports how each job's
`runs-on` maps to a Zoomies runner pool. `src/analyse.js` classifies jobs,
`src/report.js` writes the report, and `src/index.js` is the entry point.

## Commands

```sh
npm ci
npm test               # node --test, tests in test/
npm run build          # ncc bundles src/ into dist/
npm run format         # prettier
npm run check          # format check, tests and build: what CI runs
```

## Rules for every change

- `dist/` is what GitHub Actions executes. Rebuild it with `npm run build` and
  commit it with the change to `src/`; CI fails when `git diff --exit-code -- dist`
  shows a difference.
- Stay advisory and conservative: an unfamiliar or dynamic `runs-on` is
  classified for manual review, never guessed as movable.
- No runtime network access, and no token permissions beyond read-only.
- Workflow actions are pinned to full commit SHAs with the version as a comment.
- See `CONTRIBUTING.md` for the contributor checklist and `SECURITY.md` for the
  security boundary.
