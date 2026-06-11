# onboard-me

Orientation guide for `frontend-joyofenergy-Angular` — what it does, how it's structured, and how to work on it.

---

## Project purpose

`frontend-joyofenergy-Angular` is the Angular frontend for **JOY Energy**, a fictional smart energy management application. The app displays a bar chart of simulated electricity usage readings (kWh) over time and a sidebar showing current power draw, solar production, and grid feed-in statistics. It is a single-page application with no real backend — all data is generated client-side via a random time-series utility. The project appears to be a learning or kata exercise rather than a production system.

---

## Tech stack

| Concern | Technology |
|---------|-----------|
| Language | TypeScript 4.7 + JavaScript (utility files) |
| Framework | Angular 14 (EOL — upgrade to v17+ recommended) |
| Package manager | npm (use `npm install`, not `yarn` or `pnpm`) |
| Lockfile | `package-lock.json` |
| Styling | SCSS, with Basscss utility classes |
| Charting | Chart.js 3 |
| Testing (Angular) | Karma + Jasmine (`*.spec.ts`) |
| Testing (utilities) | Orphaned `.test.js` files — Jest-style, no runner configured |
| Build tool | Angular CLI 14 (`ng build`, `ng serve`, `ng test`) |
| Node requirement | 14.15+ minimum; Node 18 LTS recommended |

---

## Directory tour

```
frontend-joyofenergy-Angular/
├── src/
│   ├── app/
│   │   ├── app.component.*          Root component — shell with router-outlet
│   │   ├── app.module.ts            Root NgModule; declares all components
│   │   ├── app-routing.module.ts    Router config (currently no named routes)
│   │   ├── components/
│   │   │   ├── chart/               ChartComponent — renders the Chart.js bar chart
│   │   │   ├── main/                MainComponent — orchestrates data fetch + chart render
│   │   │   └── side-bar/            SideBarComponent — hardcoded energy stats sidebar
│   │   └── shared/
│   │       ├── models/dataModel.ts  Data interface: { time: number, value: number }
│   │       ├── services/api.service.ts  ApiService — currently empty (shell only)
│   │       └── utils/
│   │           ├── reading.js       generateReadings(), groupByDay(), sortByTime()
│   │           ├── reading.test.js  Jest-style tests (NOT WIRED — no Jest config)
│   │           ├── chart.js         renderChart(), formatDateLabel() via Chart.js
│   │           └── chart.test.js    Jest-style tests (NOT WIRED — no Jest config)
│   ├── environments/
│   │   ├── environment.ts           Dev config (production: false)
│   │   └── environment.prod.ts      Prod config (production: true)
│   ├── fonts/                       Nunito font files
│   ├── index.html                   HTML entry point
│   ├── main.ts                      Angular bootstrap
│   └── styles.scss                  Global styles
├── angular.json                     Angular CLI project config
├── karma.conf.js                    Karma test runner config
├── package.json                     Dependencies and npm scripts
├── tsconfig.json                    TypeScript config (strict: false)
└── .claude/skills/                  Sensible Harness skills (20 installed)
```

---

## Key workflows

### Run the dev server
```bash
npm start          # starts ng serve on http://localhost:4200
```

### Run tests
```bash
npm test           # ng test → Karma/Jasmine in Chrome
```

### Build for production
```bash
npm run build      # ng build → outputs to dist/
```

### Lint (not yet configured)
ESLint is not installed. See `03-code-quality-infra.md` for the gap ticket.

---

## Contribution workflow

1. **Branch**: create a feature branch off `main` — `git checkout -b feat/short-description`
2. **Commit**: use Conventional Commits format — `feat:`, `fix:`, `chore:`, `refactor:`, etc. Use `/commit` to enforce atomicity.
3. **PR**: one concern per PR. Use `/open-pr` to push and open the PR.
4. **CI**: no CI pipeline exists yet. Run `npm test` and `npm run build` locally before every PR.
5. **Merge**: use `/close-issue` to squash-merge after review.

---

## Architecture overview

The app uses a standard Angular component architecture with a shared utilities layer:

- **`MainComponent`** is the data orchestrator: it calls `getReadings()` from `reading.js` on construction, groups and sorts the data, then calls `renderChart()` from `chart.js` to draw the chart.
- **`ChartComponent`** is a presentational wrapper around a `<canvas>` element; it receives `chartData` as an `@Input` but the actual Chart.js instance is managed outside it by `renderChart()` in `chart.js` — a design inconsistency.
- **`SideBarComponent`** contains hardcoded energy stats as `Map` literals; it has no data binding to the chart data.
- **`ApiService`** is a declared injectable service with an empty body. The intent is for it to abstract the data source, but currently `MainComponent` bypasses it and calls `reading.js` directly.
- **Utility functions** (`reading.js`, `chart.js`) are plain JavaScript, not TypeScript — they have no type annotations and their tests don't currently run.

---

## Where things are

| Concern | Location |
|---------|---------|
| Energy data generation | `src/app/shared/utils/reading.js` |
| Chart rendering | `src/app/shared/utils/chart.js` |
| Data model | `src/app/shared/models/dataModel.ts` |
| Service layer (stub) | `src/app/shared/services/api.service.ts` |
| Environment config | `src/environments/environment*.ts` |
| Global styles | `src/styles.scss`, `src/index.scss`, `src/basscss.scss` |
| Test runner config | `karma.conf.js` |
| Build config | `angular.json` |

---

## What the agent should NOT do autonomously

From `AGENTS.md`:

**Security**
- Never read `.env*`, `*.key`, `*.pem`, or files inside `~/.ssh/`, `~/.aws/` unless explicitly instructed
- Never commit secrets or credentials; if a file is gitignored, treat that as intentional
- Never use `--no-verify` or force-push without explicit human approval

**Scope**
- Ask before adding dependencies, restructuring directories, or implementing unrequested features
- Ask before modifying CI/CD pipelines or authentication configuration
- Confirm before any irreversible operation: deleting files, dropping data, force-pushing

**Quality**
- Run the test suite before committing; failing tests block the commit
- Never skip or comment out tests to make the suite green
- One concern per commit — if "and" appears in the commit message, split it

---

## Known gaps to be aware of

| Gap | Impact | Report |
|-----|--------|--------|
| No `.gitignore` | `node_modules/` can be committed | `06-security.md` |
| No CI pipeline | No automated quality gates | `05-ci-cd-conventions.md` |
| No ESLint | Private API imports go undetected | `03-code-quality-infra.md` |
| `.test.js` tests don't run | Utility logic is untested | `02-test-quality.md` |
| Angular 14 EOL | Security patches unavailable | `08-dependency-health.md` |
| `ApiService` is empty | Components bypass the service layer | `04-architecture.md` |
