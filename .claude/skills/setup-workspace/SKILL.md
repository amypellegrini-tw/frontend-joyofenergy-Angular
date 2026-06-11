# setup-workspace

Set up a local development environment for `frontend-joyofenergy-Angular` from scratch.

---

## Prerequisites check

Before starting, verify these are installed on your machine:

- [ ] **Node.js** — project requires Node 14.15+; Node 18 LTS recommended. Check: `node --version`
  - If not installed: use [nvm](https://github.com/nvm-sh/nvm) — `nvm install 18 && nvm use 18`
  - Note: no `.nvmrc` is committed yet; use Node 18 LTS.
- [ ] **npm** — bundled with Node. Check: `npm --version`
- [ ] **Angular CLI** (optional, for `ng` commands globally) — `npm install -g @angular/cli@14`
  - Or use the local version via `npx ng` after install.

---

## Step 1 — Install dependencies

```bash
npm install
```

**Verify**: `node_modules/` directory exists and contains `@angular/` packages.

```bash
ls node_modules/@angular/core
```

Expected: directory listing of `@angular/core`.

---

## Step 2 — Start the development server

```bash
npm start
# or: npx ng serve
```

**Verify**: Open `http://localhost:4200/` in a browser. You should see the JOY Energy Angular app with a bar chart of energy readings and a sidebar.

---

## Step 3 — Run the test suite

```bash
npm test
# or: npx ng test
```

This opens a Chrome browser window running Karma/Jasmine tests. You should see 6 tests pass (5 component/service specs).

> **Note**: `src/app/shared/utils/reading.test.js` and `chart.test.js` contain additional tests but currently have no Jest runner configured. They will **not** run with `npm test`. This is a known gap — see `02-test-quality.md`.

**Verify**: Karma reports "SUMMARY: X tests, 0 failures".

---

## Step 4 — Build the project

```bash
npm run build
# produces: dist/angular-frontend-developer-joyofenergy/
```

**Verify**: `dist/` directory exists after the build.

```bash
ls dist/angular-frontend-developer-joyofenergy/
```

Expected: `index.html`, `main.*.js`, font and asset files.

---

## Step 5 — Environment setup

- No `.env` file is needed — the app has no environment variables beyond Angular's `src/environments/environment.ts`.
- For production builds, `src/environments/environment.prod.ts` is substituted automatically by Angular CLI.
- No backend service is required; the app generates random energy readings locally via `src/app/shared/utils/reading.js`.

---

## Known gaps (address these before your first commit)

- [ ] No `.gitignore` — add one immediately to avoid committing `node_modules/` or `dist/` (see `06-security.md`)
- [ ] No ESLint or Prettier — code quality is unenforced locally
- [ ] No pre-commit hooks — nothing enforces commit message format or code quality at commit time
- [ ] Angular 14 is EOL — consider upgrading before adding new features

---

## Troubleshooting

| Symptom | Fix |
|---------|-----|
| `ng: command not found` | Use `npx ng` or install globally: `npm i -g @angular/cli@14` |
| Chrome not found by Karma | Install Chrome or set `CHROME_BIN` env var |
| Port 4200 already in use | Pass `--port 4201` to `ng serve` |
| Build fails on TypeScript errors | Run `npx ng build 2>&1` to see detailed errors |
