# Assessment: Code Quality Infrastructure
**Repository**: frontend-joyofenergy-Angular | **Date**: 2026-06-11 | **Score**: 10/100 (F)

## Summary
The code quality infrastructure is nearly absent. The only quality gate present is the committed `package-lock.json` lockfile. There is no linter (no ESLint config), no formatter (no Prettier config), no pre-commit hooks, and TypeScript's strict mode is explicitly disabled (`"strict": false` in `tsconfig.json`). The Angular compiler adds some strictness (`strictTemplates`, `strictInjectionParameters`) but the TypeScript compiler itself will allow implicit `any`, unsafe assignments, and other common error classes. There is no `.editorconfig` to enforce consistent whitespace across editors. The utility files (`reading.js`, `chart.js`) are plain JavaScript rather than TypeScript, bypassing the type system entirely.

## Present
- [x] `package-lock.json` — lockfile committed, enables reproducible installs
- [x] `tsconfig.json` `angularCompilerOptions.strictTemplates: true` — template type checking enabled
- [x] `tsconfig.json` `angularCompilerOptions.strictInjectionParameters: true` — DI type safety
- [x] `tsconfig.json` `noImplicitOverride`, `noPropertyAccessFromIndexSignature`, `noImplicitReturns`, `noFallthroughCasesInSwitch` — individual strictness flags present

## Gaps

### P0 — Blocking
- **No linter configured** — No `.eslintrc`, `eslint.config.*`, or ESLint `devDependency` present. Code style is unenforced; the `rxjs/internal/Observable` private-API import in two files is a concrete example of what goes undetected.
  - Impact: Private API imports, unused imports, and style inconsistencies accumulate silently.
  - Suggested ticket: "Add ESLint with `@angular-eslint/recommended` and `@typescript-eslint/recommended`"

### P1 — Important
- **TypeScript `strict: false`** — The main `tsconfig.json` has `"strict": false`, disabling `strictNullChecks`, `strictFunctionTypes`, `noImplicitAny`, and others. The utility files `reading.js` and `chart.js` are plain `.js`, not TypeScript at all.
  - Impact: Type errors that TypeScript would catch in strict mode silently pass the compiler.
  - Suggested ticket: "Enable TypeScript strict mode and convert utility .js files to .ts"

- **No formatter configured** — No Prettier or equivalent. Indentation and style are inconsistent across files (e.g. mixed trailing whitespace in component files).
  - Impact: PRs contain noisy formatting diffs; code review focuses on style rather than logic.
  - Suggested ticket: "Add Prettier with a project-level config and integrate with pre-commit"

### P2 — Notable
- **No pre-commit hooks** — No Husky, Lefthook, or `pre-commit` framework. Linting, formatting, and tests are not enforced at commit time.
  - Suggested ticket: "Add Husky + lint-staged to run ESLint and Prettier on staged files before commit"

- **No `.editorconfig`** — Editor whitespace settings are not standardised. Different editors may produce different line endings or indentation.
  - Suggested ticket: "Add .editorconfig with Angular project defaults"

### P3 — Nice-to-have
- **Utility files are plain JavaScript** — `src/app/shared/utils/reading.js` and `chart.js` are not TypeScript. They are used by TypeScript components but have no type annotations.
  - Suggested ticket: "Convert reading.js and chart.js to TypeScript with typed signatures"

## Suggested Tickets (for BA agent)
| Title | Context | Acceptance Criteria |
|-------|---------|---------------------|
| Add ESLint with Angular/TypeScript rules | No linter configured | `npm run lint` runs ESLint; passes on current codebase; private-API import flagged |
| Enable TypeScript strict mode | strict: false in tsconfig.json | tsconfig.json has "strict": true; codebase compiles cleanly |
| Add Prettier | No formatter configured | `.prettierrc` present; `npm run format:check` runs in CI |
| Add pre-commit hooks | No hooks enforced | Husky runs ESLint + Prettier check on staged files before every commit |
