# Verification Plan — Filter tasks by priority

*Produced with the `generate-verification-plan` skill. Each acceptance criterion maps to a verification method; scored 0–2 per the 6 gates.*

## AC → verification map

| AC | Verification method | Type |
|----|---------------------|------|
| AC-1 `?priority=high` → priority-2 only | Integration test: seed 3 tasks (0/1/2), assert response contains only the priority-2 task | Automated |
| AC-2 medium/low → 1/0 | Same test, parametrized for `medium` and `low` | Automated |
| AC-3 no param = unchanged | Integration test: response with no `priority` equals the pre-change baseline set | Automated (regression) |
| AC-4 priority + status AND | Integration test: `?priority=high&status=<open>` returns only open high-priority tasks | Automated |
| AC-5 invalid value → 400 | Integration test: `?priority=urgent` → `400` + error body | Automated |
| AC-6 requires auth | Integration test: unauthenticated request → `401` | Automated |

## Commands

- `npm run backend:test:integration` — runs the new `tasks-priority-filter.test.js`.
- `npm run backend:lint` — style/lint gate.
- Manual smoke: `npm run db:reset-and-seed`, `npm run backend:dev`, then `curl -b <session> '/api/tasks?priority=high'`.

## Existing checks to reuse

- The integration harness (`request.agent(app)`, `/api/login`, `createTestUser`) already exists — no new tooling.
- Do **not** modify existing task-filter tests; AC-3/AC-4 exist specifically to prove no regression.

## 6-gate self-score (0–2)

| Gate | Score | Note |
|------|-------|------|
| Spec compliance | 2 | Every AC maps to an automated test. |
| Scope control | 2 | Change confined to query builder + route param + one test file. |
| Test quality | 2 | Tests assert behavior (filtered result sets, status codes), not implementation. |
| Risk | 2 | No migration, no data write; invalid input handled; regression covered. |
| Maintainability | 2 | Mapping isolated in one helper; follows existing layering. |
| Evidence | 2 | Test output + curl smoke prove behavior without re-reading all code. |

**Total: 12/12** — review-ready once the tests are green and Review gate 3 is signed off.
