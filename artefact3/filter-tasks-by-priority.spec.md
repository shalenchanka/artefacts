# Spec — Filter tasks by priority

*Produced with the `generate-spec` skill. Codebase: `tududi-agentic`. No implementation in this document.*

## 1. Business Goal

Let a user narrow their task list to a single priority level so they can focus on what matters first, without changing any existing task data or other filters.

## 2. User / System Problem

`GET /api/tasks` supports several filters but none for priority. Users with long lists have no server-side way to see only high-priority tasks; the UI would otherwise have to fetch everything and filter client-side.

## 3. Current Behavior

- `GET /api/tasks` (`backend/modules/tasks/routes.js`) returns the authenticated user's tasks, with query filtering assembled in `backend/modules/tasks/queries/query-builders.js`.
- The `Task` model (`backend/models/Task.js`) stores `priority` as an integer, defaulting to `0`. The codebase treats `0 = low`, `1 = medium`, `2 = high` (see the normalization in `backend/modules/tasks/queries/metrics-computation.js`).
- The Today plan already orders by `['priority', 'DESC']` (`backend/modules/tasks/queries/metrics-queries.js`), so priority is already a first-class concept.

## 4. Expected Behavior

- `GET /api/tasks?priority=high` returns only the user's tasks whose priority is `high` (`2`). Same for `medium` (`1`) and `low` (`0`).
- Accepts the string values `low` / `medium` / `high`. An absent `priority` param preserves today's behavior exactly (no filtering).
- Combines with existing filters (e.g. status) using AND — priority narrows the existing result set, it does not replace other filters.
- An invalid value (e.g. `priority=urgent`) returns `400` with a clear message rather than silently returning everything.

## 5. Technical Scope

- Parse and validate the `priority` query param in the `GET /tasks` path.
- Extend the where-clause assembly in `query-builders.js` to add `priority` when present.
- Map the string level → stored integer in one place, reusing the existing low/medium/high convention.

## 6. Out of scope

- Multi-select priority (e.g. `priority=high,medium`).
- Changing the default sort order.
- Any frontend work beyond wiring the existing filter UI (tracked separately).
- Migrations or model changes — `priority` already exists.

## 7. Constraints

- Backend conventions from `AGENTS.md`: routes → repository/queries → models; no business logic in routes.
- No new dependencies.
- Must not weaken or change existing task filters or their tests.

## 8. Acceptance Criteria

- **AC-1** `GET /api/tasks?priority=high` returns only priority-2 tasks for the authenticated user.
- **AC-2** `medium` → priority 1, `low` → priority 0.
- **AC-3** No `priority` param → identical response to today (regression-safe).
- **AC-4** `priority` combines with an existing `status` filter (AND).
- **AC-5** Invalid `priority` value → `400` with an explanatory error body.
- **AC-6** Requires authentication (same as the rest of `/api/tasks`).

## 9. Assumptions

- The low/medium/high → 0/1/2 mapping in `metrics-computation.js` is the intended convention (confirm with a maintainer; if wrong, only the mapping helper changes).
- No existing client already sends a `priority` query param with a different meaning.
