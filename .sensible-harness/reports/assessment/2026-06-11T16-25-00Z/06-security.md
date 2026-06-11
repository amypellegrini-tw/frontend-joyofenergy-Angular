# Assessment: Security Baseline
**Repository**: frontend-joyofenergy-Angular | **Date**: 2026-06-11 | **Score**: 30/100 (F)

## Summary
The security baseline is minimal. The single most critical gap is the missing `.gitignore` — the repository has no `.gitignore` file at all, meaning `node_modules/`, environment files, build artefacts, and any locally created `.env` file could be committed by accident. Angular CLI projects generate a `.gitignore` by default; its absence here is an oversight. No secrets were found in tracked source files. There is no `.env.example`, no security scanning in CI (there is no CI), and no auth documentation. Dependencies use caret (`^`) ranges rather than exact pinning, though this is acceptable practice for a frontend app that relies on lockfile integrity.

## Present
- [x] No secrets detected in tracked source files (scanned `src/**/*.ts`, `src/**/*.js`)
- [x] `package-lock.json` present — lockfile prevents unexpected transitive dependency changes
- [x] Angular 14's HTTP client includes XSRF protection by default (framework-level)
- [x] No backend endpoints in this repo — attack surface is limited to the browser context

## Gaps

### P0 — Blocking
- **No `.gitignore`** — The repository has no `.gitignore` file. Running `npm install` creates a `node_modules/` directory (800MB+) that is not excluded. Any locally created `.env` file would be committed. Build artefacts in `dist/` would be tracked.
  - Impact: Accidental commit of `node_modules/` or a credential file; bloated repository history.
  - Suggested ticket: "Add .gitignore with Angular CLI defaults (node_modules/, dist/, .env*)"

### P1 — Important
- **No `.env.example`** — There is no documented list of environment variables the application uses. `src/environments/environment.ts` hardcodes configuration but there is no template for production values.
  - Impact: Developers setting up the project have no reference for required configuration; secrets may be added inline.
  - Suggested ticket: "Add .env.example documenting required environment variables"

- **No security scanning** — There is no `npm audit`, Dependabot, Snyk, or equivalent in CI (or anywhere). Angular 14 is past its EOL support window (November 2023); known vulnerabilities in its dependency tree are not surfaced.
  - Impact: Vulnerable dependencies accumulate silently.
  - Suggested ticket: "Add `npm audit` step to CI pipeline and enable Dependabot alerts"

### P2 — Notable
- **Angular 14 is EOL** — Released May 2022, EOL November 2023. The framework and its dependencies may have unpatched CVEs. Latest Angular is v17/18 (2024).
  - Suggested ticket: "Upgrade Angular from 14 to 17/18 (LTS)"

- **Dependencies use caret ranges** — `"^14.0.0"` allows minor and patch updates. Combined with a committed lockfile this is acceptable, but direct installs without the lockfile will pull potentially-breaking versions.
  - Suggested ticket: "Consider pinning critical Angular dependencies to exact versions"

### P3 — Nice-to-have
- **No auth/authz documentation** — The app appears to have no authentication in its current state, but there is no explicit documentation confirming this or describing what security model is planned.

## Contradictions
- None detected in source files, but the absence of `.gitignore` means tracking history may already contain build artefacts if the repo was set up without it.

## Suggested Tickets (for BA agent)
| Title | Context | Acceptance Criteria |
|-------|---------|---------------------|
| Add .gitignore | No .gitignore exists | .gitignore includes node_modules/, dist/, .env*, *.key; verified with `git check-ignore` |
| Add .env.example | No environment variable template | .env.example documents all environment variables referenced in environments/ |
| Add npm audit to CI | No security scanning | CI step runs `npm audit --audit-level=high`; fails on high/critical CVEs |
| Upgrade Angular to supported LTS | Angular 14 is EOL | Angular upgraded to v17 or v18; all tests pass after upgrade |
