# Assessment: Dependency Health
**Repository**: frontend-joyofenergy-Angular | **Date**: 2026-06-11 | **Score**: 55/100 (F)

## Summary
The lockfile (`package-lock.json`) is present and committed, providing reproducible installs. The dependency count is modest: 11 direct runtime dependencies and 14 devDependencies. The primary concern is that Angular 14 is past its EOL support window (November 2023) — the framework and its peer dependencies are receiving no security patches. No Node.js version is specified (no `.nvmrc`, `.tool-versions`, or `engines` field in `package.json`), so the project can be installed on any Node version, including unsupported ones. Two source files import from `rxjs/internal/Observable` (a private API path), which is an undeclared/unstable dependency on an internal implementation detail. The `.test.js` files use Jest APIs (`toHaveLength`, `toMatchObject`) but Jest is not declared as a dependency.

## Present
- [x] `package-lock.json` committed — reproducible installs
- [x] 11 direct runtime dependencies (not excessive for an Angular app)
- [x] 14 devDependencies (reasonable for an Angular project)
- [x] No private registry configured (standard npm registry)

## Gaps

### P1 — Important
- **Angular 14 is EOL** — Angular 14 reached end-of-life in November 2023. It no longer receives security patches. Latest Angular LTS is v17/18 (as of 2026 this is v19+).
  - Impact: Known CVEs in Angular 14 and its dependency tree go unpatched; any npm audit will surface outdated packages.
  - Suggested ticket: "Upgrade Angular from 14 to current LTS (v17/18)"

- **Node.js version not specified** — No `.nvmrc`, `.node-version`, `.tool-versions`, or `engines` field in `package.json`. Angular 14 requires Node 14.15+, but a developer on Node 12 or Node 22 may encounter subtle differences.
  - Impact: Dev environment inconsistency; CI may use a different Node version than local development.
  - Suggested ticket: "Add .nvmrc specifying Node 18 LTS (minimum for Angular 14+)"

### P2 — Notable
- **Jest used but not declared** — `src/app/shared/utils/reading.test.js` and `chart.test.js` use Jest matchers (`toHaveLength`, `toMatchObject`) but Jest is not listed in `devDependencies` and no Jest config exists. These tests cannot run.
  - Suggested ticket: "Add Jest as a devDependency and configure it to run *.test.js files"

- **`rxjs/internal/Observable` is an undeclared private path** — While `rxjs` is a declared dependency, importing from its `internal/` subpath is an unstable API not covered by the package's semver contract.
  - Suggested ticket: "Replace `rxjs/internal/Observable` imports with `rxjs` public API"

### P3 — Nice-to-have
- **No `engines` field in `package.json`** — Documenting the required Node version in `package.json#engines` prevents accidental installation on incompatible runtimes.
  - Suggested ticket: "Add `engines` field to package.json specifying Node >=18"

## Suggested Tickets (for BA agent)
| Title | Context | Acceptance Criteria |
|-------|---------|---------------------|
| Upgrade Angular to current LTS | Angular 14 is EOL (Nov 2023) | Angular upgraded to v17 or later; all tests pass; `npm audit` shows no critical CVEs |
| Add .nvmrc for Node version pinning | No Node version specified | .nvmrc specifies Node 18 LTS; CI uses this version |
| Add Jest dependency | Jest used in tests but not installed | Jest added to devDependencies; `npm test` (or parallel) runs *.test.js files |
