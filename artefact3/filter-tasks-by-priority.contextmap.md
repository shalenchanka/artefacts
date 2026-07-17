# Context Map — Filter tasks by priority

*Produced with the `generate-context-map` skill. Shows what context the agent needed, and what to ignore.*

## Hot context — needed right now

- `filter-tasks-by-priority.spec.md` and `filter-tasks-by-priority.plan.md` (this feature).
- `backend/modules/tasks/queries/query-builders.js` — where the task where-clause is assembled (the change site).
- `backend/modules/tasks/routes.js` — the `GET /tasks` handler (query param entry point).
- `backend/models/Task.js` — the `priority` field definition.

## Warm context — reusable project guidance

- `AGENTS.md` — backend layering (routes → repository/queries → models), test expectations, approval gates.
- `backend/modules/tasks/queries/metrics-computation.js` — the low/medium/high → 0/1/2 convention to reuse.
- `backend/tests/integration/areas.test.js` — the integration-test pattern (`request.agent(app)`, `/api/login`, `createTestUser`).

## Cold context — investigate only if surprised

- `backend/modules/tasks/queries/metrics-queries.js` — existing `['priority','DESC']` ordering (confirms priority is first-class; not changed here).
- `backend/modules/tasks/repository.js` — only if the query builder turns out not to be the single filtering site.

## Resources to ignore

- The recurring/deferred/due task services (`recurringTaskService.js`, `deferredTaskService.js`, `dueTaskService.js`) — unrelated to filtering.
- Frontend `frontend/components/Task/*` — no UI change in this artifact.
- CalDAV / Telegram / AI-assistant modules — out of scope.

## Notes on context modifications

The first attempt loaded the whole `tasks` module (35 KB `routes.js` + all services) into context, which buried the actual change site. Narrowing Hot context to the query builder + model + one integration-test example was enough to plan the change and made review far easier.
