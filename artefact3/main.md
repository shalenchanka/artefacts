# Artifact 3 Main — Agentic Workflow End-to-End

**Codebase:** [`tududi-agentic`](https://github.com/killroy192/tududi-agentic) (the canonical bootcamp practice repo)
**Feature:** Filter tasks by priority — a small, bounded change to `GET /api/tasks`

This artifact documents *how* the work was done — the full evidence chain from work item to a review-ready change — not just the code. It is the **live worked example** on the Tudi codebase.

---

1. **Original work item:** [Feature.FilterTasksByPriority.Story.md](../stories/Feature.FilterTasksByPriority.Story.md)

2. **Spec** → [filter-tasks-by-priority.spec.md](./filter-tasks-by-priority.spec.md)
   - Why a spec: turns a one-line request into 9 explicit sections (goal, current vs expected behavior, scope, out-of-scope, acceptance criteria, assumptions) so the agent doesn't guess.
   - Tradeoff: a few minutes up front; pays off by making the plan and verification mechanical.

3. **Plan** → [filter-tasks-by-priority.plan.md](./filter-tasks-by-priority.plan.md)
   - Atomic TDD steps with three explicit **human review gates** (confirm the priority mapping, confirm the failing test proves behavior, final pre-PR approval).
   - Scope creep removed: multi-value priority, sort changes, and frontend UI are listed as non-goals.

4. **Context map** → [filter-tasks-by-priority.contextmap.md](./filter-tasks-by-priority.contextmap.md)
   - The challenge it solved: the first attempt loaded the entire 35 KB `tasks` module and buried the real change site. Narrowing Hot context to the query builder + model + one test example made the change and its review tractable.

5. **Code diff / PR:** *illustrative* — this evidence pack is the deliverable for Artifact 3. In a real submission this links to the PR against `tududi-agentic` implementing the plan (change confined to `queries/query-builders.js`, the `GET /tasks` route param, and a new integration test).

6. **Verification** → [filter-tasks-by-priority.verification.md](./filter-tasks-by-priority.verification.md)
   - Every acceptance criterion maps to an automated integration test (`npm run backend:test:integration`), including two regression ACs that prove existing filters are untouched. 6-gate self-score: 12/12.

---

## How this connects to Artifact 1

The workflow above is driven by the reusable skills from Artifact 1: `generate-spec` produced §2, `generate-plan` produced §3, `generate-context-map` produced §4, and `generate-verification-plan` produced §6. That is the point of the toolkit — the same skills produce a repeatable evidence chain on any feature.
