---
name: be-implement-epic
description: >-
  Implement a backend module or Epic under backend/ from docs/arch/ and
  docs/ba/epics/<epic-slug>/, covering DB migrations, modular services/routes,
  RBAC, cross-cutting guards (validation, logging, feature toggles if defined),
  and automated unit/integration tests.
---

# Backend Epic Implementation

Follow this procedure when implementing a new backend module, Epic, or API endpoint under `backend/`.

## Steps

1. **Load specifications & inspect existing codebase**
   - Read `docs/arch/tech-stack.md`, `docs/arch/erd.md`, `docs/arch/api-contract.md`, and the target Epic's `docs/ba/epics/<epic-slug>/spec.md` & `user-stories.md`.
   - Inspect existing files in `backend/` to match established folder layout, error-handling helpers, and naming conventions.
   - If the API contract or ERD has a blocker or missing field, stop and report it instead of silently inventing undocumented behavior.

2. **Database migration & models**
   - Create/update migration scripts and schema models strictly matching `docs/arch/erd.md` (including foreign keys, unique constraints, and performance indexes).
   - Keep migrations reversible and safe.

3. **Implement module layers cleanly**
   - Keep strict separation: **Routes/Controllers** (HTTP & validation) → **Services** (business rules & transactions) → **Repositories/Data Access**.
   - Enforce server-side **RBAC** and all cross-cutting middleware defined in `docs/arch/system-design.md` (e.g., feature-toggle/maintenance guards, rate limiting).
   - Emit structured audit/system logs for key actions (errors, auth events, admin/state-changing actions) without leaking secrets or PII.
   - Handle concurrency/edge cases cleanly (e.g., transactional updates, race conditions on limited capacity/inventory, UTC deadline checks).

4. **Write automated tests**
   - Write unit tests for core domain business rules, calculations, and RBAC logic.
   - Write integration/API tests covering happy paths (`2xx`) and negative cases (`401`, `403`, `409`, `422`, and any `503`/maintenance codes in `docs/arch/api-contract.md`) matching the `Given/When/Then` criteria in `user-stories.md`.

5. **Verify before handoff**
   - Run typecheck/lint, migrations (if local DB available), and the test suite via `run_command`.
   - Report changed files, test results (actual command output), and any follow-up notes for `dev-fe` or `qa-engineer`.
