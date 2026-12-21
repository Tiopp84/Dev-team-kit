---
name: fe-implement-epic
description: >-
  Implement a frontend feature or Epic under frontend/ following
  docs/design/design-system.md, docs/design/screens.md, and
  docs/arch/api-contract.md, covering typed API integration, responsive
  mobile-first UI, all edge states (loading/empty/error/permission/unavailable),
  accessibility, and component tests.
---

# Frontend Epic Implementation

Follow this procedure when implementing a new frontend page, component group, or Epic under `frontend/`.

## Steps

1. **Load specifications & inspect existing codebase**
   - Read `docs/design/design-system.md`, relevant screen specs in `docs/design/`, `docs/arch/api-contract.md`, and `docs/ba/epics/<epic-slug>/user-stories.md`.
   - Inspect `frontend/` to reuse existing UI primitives, API client wrappers, auth context, and routing patterns — avoid duplicating components.

2. **Define API types & client layer**
   - Create strongly typed request/response interfaces matching `docs/arch/api-contract.md`.
   - Ensure the shared API client handles `401` (redirect/refresh), `403` (permission notice), and `503` (graceful unavailable/maintenance notice if defined in `docs/arch/api-contract.md`) uniformly.

3. **Build UI components & pages (Mobile-First)**
   - Implement reusable components using Design Tokens from `docs/design/design-system.md`.
   - Implement every required screen state: *Default*, *Loading (skeleton)*, *Empty*, *Error*, *Validation*, and *Permission/Unavailable*.
   - Verify keyboard navigation (`Tab`/`Enter`/`Esc`), semantic labels (`aria-*`, `<label>`), touch target sizes (`≥44×44px`), and clean text wrapping on small viewports.

4. **Write tests & verify build**
   - Write component/interaction tests covering key `Given/When/Then` user journeys (including validation and error states).
   - Run lint, typecheck, unit/component tests, and production build via `run_command`.
   - Report changed files, build/test output, and any UX/API discrepancies found.
