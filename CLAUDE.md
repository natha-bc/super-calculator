# Super Calculator

## Project overview
A minimal Angular 19 calculator built as a teaching tool. The app itself is simple
by design — the point is the exercises in `requirements.md`, not the calculator.

## Tech stack
- Angular 19 (standalone components, no NgModules)
- TypeScript 5.7
- Karma + Jasmine for unit tests

## How to run
- **Requires Node.js 18 or 20** — newer major versions (e.g. 22+) are not supported by
  this Angular CLI version and will fail.
- Install: `npm install`
- Dev server: `npm start` → http://localhost:4200
- Tests: `ng test` (no `npm test` script is defined in `package.json`)

## Project structure
- `src/app/app.component.ts` — all calculator state and button handlers
- `src/app/app.component.html` — template (digit/operator buttons, display, theme toggle)
- `src/app/app.component.css` — styling, including dark/light theme rules
- `src/app/app.component.spec.ts` — Jasmine tests, several left as `pending(...)` placeholders
- `requirements.md` — the authoritative task list for this repo's exercises

## Exercises
Defined in `requirements.md`. On `main`, these are intentionally left as stubs with
`TODO` comments — don't "fix" them unless a task explicitly asks you to implement one:
- Exercise 1 — `pressToggleSign()`
- Exercise 2 — `pressPercent()`
- Exercise 3 — `toggleTheme()` + light-mode CSS in `app.component.css`

Each exercise typically lives on its own `feature/*` branch with a matching PR.

## Coding conventions
- Standalone components only — no NgModules
- JSDoc-style comments on public methods explaining *why*, not just what
- Keep exercise TODO comments intact until the exercise is actually being implemented
