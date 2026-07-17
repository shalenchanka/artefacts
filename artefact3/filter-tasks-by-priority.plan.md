# Implementation Plan — Filter tasks by priority

*Produced with the `generate-plan` skill (Plan Mode). No code in this document — atomic steps only, with human review + TDD checkpoints.*

## Confirmed facts

- `GET /tasks` is defined in `backend/modules/tasks/routes.js` and delegates filtering to `backend/modules/tasks/queries/query-builders.js`.
- `Task.priority` is an integer (`backend/models/Task.js`); convention `low=0 / medium=1 / high=2` (`queries/metrics-computation.js`).
- Integration tests use `supertest` + `request.agent(app)` against `/api/...` (`backend/tests/integration/*.test.js`).

## Assumptions (human to confirm)

- The 0/1/2 mapping is authoritative. → **Review gate 1** before coding.
- No other consumer relies on a `priority` query param today.

## Files / modules involved

- `backend/modules/tasks/queries/query-builders.js` — add priority to the where clause.
- `backend/modules/tasks/routes.js` — read + validate the `priority` query param, pass it down.
- (new) `backend/tests/integration/tasks-priority-filter.test.js` — AC coverage.
- Possibly a small helper `mapPriorityLevel(level)` colocated with the query builder.

## Atomic steps (TDD)

1. **Add a failing integration test** `tasks-priority-filter.test.js` covering AC-1 (`?priority=high`) and AC-3 (no param = unchanged). Run `npm run backend:test:integration` → confirm it fails for the right reason. → **Review gate 2** (test proves the behavior, not the implementation).
2. Add `mapPriorityLevel('low'|'medium'|'high') → 0|1|2` helper next to `query-builders.js`; return `undefined` for unknown input.
3. In `query-builders.js`, when a mapped priority is present, add `priority` to the where clause (AND with existing conditions).
4. In `routes.js` `GET /tasks`, read `req.query.priority`; if present and invalid → `400` with a message (AC-5); if valid → pass the mapped value into the query builder.
5. Extend the test to cover AC-2 (medium/low), AC-4 (priority + status AND), AC-5 (invalid → 400), AC-6 (auth). Run integration + `npm run backend:lint`.
6. Manual smoke: `db:reset-and-seed`, start backend, `curl /api/tasks?priority=high` with a session. → **Review gate 3** (final human approval before PR).

## Risks

- Silent behavior change if the where-clause merge overwrites existing conditions → covered by AC-3/AC-4 regression tests.
- Wrong mapping → isolated to `mapPriorityLevel`; single place to fix.

## Explicit non-goals

- Multi-value priority, sort changes, frontend filter UI, migrations.

## Verification mapped to acceptance criteria

See `filter-tasks-by-priority.verification.md` — each AC maps to a test or a manual check.
