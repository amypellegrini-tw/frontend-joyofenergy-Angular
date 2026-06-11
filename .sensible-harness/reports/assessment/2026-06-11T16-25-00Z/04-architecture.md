# Assessment: Architecture
**Repository**: frontend-joyofenergy-Angular | **Date**: 2026-06-11 | **Score**: 55/100 (F)

## Summary
The project follows a recognisable Angular component-based architecture with a shared utilities layer. The top-level structure (`app/components/`, `app/shared/models/`, `app/shared/services/`, `app/shared/utils/`) is consistent with Angular community conventions. There are three UI components (`MainComponent`, `SideBarComponent`, `ChartComponent`) and a service (`ApiService`) that currently has no implementation. The most significant architectural concern is that utility files (`reading.js`, `chart.js`) are plain JavaScript rather than TypeScript, creating a typed/untyped boundary inside the same shared layer. Two components import from `rxjs/internal/Observable` — a private implementation path not part of the public RxJS API — which will break on minor RxJS upgrades. The architecture is undocumented; there is no description of why the component decomposition was chosen or what the intended data flow is.

## Present
- [x] Detectable Angular component-based pattern
- [x] `src/app/components/` — presentational UI components (chart, main, side-bar)
- [x] `src/app/shared/models/` — shared data model (`Data` interface)
- [x] `src/app/shared/services/` — Angular injectable service (`ApiService`)
- [x] `src/app/shared/utils/` — pure utility functions (reading data generation, chart rendering)
- [x] `src/environments/` — environment-specific configuration (dev/prod)
- [x] `src/app/app-routing.module.ts` — routing configured
- [x] `src/app/app.module.ts` — root NgModule with all components declared

## Gaps

### P1 — Important
- **Private RxJS API imported in two files** — `src/app/components/side-bar/side-bar.component.ts:3` and `src/app/shared/services/api.service.ts:3` both import `Observable` from `rxjs/internal/Observable` instead of the public path `rxjs`. This is an internal implementation detail of RxJS; it is not covered by semver guarantees.
  - Impact: RxJS patch or minor updates may rename or remove this path, breaking the build silently.
  - Suggested ticket: "Fix private RxJS import: replace `rxjs/internal/Observable` with `rxjs` in all files"

- **Utilities are plain JavaScript, not TypeScript** — `src/app/shared/utils/reading.js` and `chart.js` are untyped. They are imported by TypeScript components but have no type annotations, making the type boundary invisible and error-prone.
  - Impact: Callers in TypeScript receive `any` types from these utilities; type errors in utility consumers are suppressed.
  - Suggested ticket: "Convert utility files to TypeScript (reading.ts, chart.ts) with typed signatures"

### P2 — Notable
- **Architecture is undocumented** — There is no description of why three components exist, what each renders, or how data flows from `ApiService` through `MainComponent` to `ChartComponent`.
  - Suggested ticket: "Add ARCHITECTURE.md documenting component roles and data-flow diagram"

- **`ApiService` is a shell** — `src/app/shared/services/api.service.ts` has an empty implementation body. The constructor signature imports `getReadings` from `reading.js` and `Data` model, but no method is exposed. Components call `getReadings` directly, bypassing the service layer.
  - Impact: The service abstraction is ineffective; components are tightly coupled to the utility implementation.
  - Suggested ticket: "Implement ApiService methods; have MainComponent depend on the service, not the utility directly"

### P3 — Nice-to-have
- **`MainComponent` constructor does async work** — `this.createChart()` is called in the constructor rather than in `ngOnInit`. Angular lifecycle hooks exist to separate initialisation from construction; calling async logic in the constructor can cause issues with change detection and testing.
  - Suggested ticket: "Move createChart() call from constructor to ngOnInit in MainComponent"

## Contradictions
- `AGENTS.md` Directory layout section is empty — no architectural claims to contradict, but this means agents operate without structural context.

## Suggested Tickets (for BA agent)
| Title | Context | Acceptance Criteria |
|-------|---------|---------------------|
| Fix private RxJS import | `rxjs/internal/Observable` used in 2 files | All Observable imports use `import { Observable } from 'rxjs'` |
| Convert utilities to TypeScript | reading.js and chart.js are plain JS | reading.ts and chart.ts with typed function signatures; build passes |
| Implement ApiService | ApiService body is empty | ApiService exposes a typed method; MainComponent calls it instead of reading.js directly |
| Add ARCHITECTURE.md | No architecture documentation | Document describes component roles, data flow, and shared layer purpose |
