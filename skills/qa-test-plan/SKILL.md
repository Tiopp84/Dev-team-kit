---
name: qa-test-plan
description: >-
  Generate traceable Test Plans and Test Cases (docs/qa/test-plan.md or
  docs/qa/epics/<epic-slug>/test-cases.md) directly from BA User Stories
  (Given/When/Then), BRD requirements, and API Contracts, covering happy paths,
  edge cases, RBAC security, and NFR/resilience scenarios.
---

# QA Test Plan & Traceable Test Cases

Follow this procedure before or alongside implementation to define clear verification criteria for an Epic or release.

## Steps

1. **Load specifications**
   - Read `docs/ba/brd.md`, target `docs/ba/epics/<epic-slug>/spec.md` & `user-stories.md`, `docs/arch/api-contract.md`, and `docs/design/` (if UI testing is in scope).

2. **Design Test Cases with full traceability**
   Create test cases (`TC-01`, `TC-02`, ... or `<EPIC>-TC-01`) grouped into 4 mandatory categories:
   - **Functional Happy Paths**: Direct 1-to-1 coverage of every `Given / When / Then` in `user-stories.md`.
   - **Boundary & Edge Cases**: Domain limits, deadlines, state transitions, concurrency/race conditions, invalid or extreme inputs/uploads.
   - **Security & RBAC**: Unauthenticated access (`401`), wrong role (`403` across every role boundary in `docs/ba/brd.md`), cross-tenant/IDOR access, input/upload validation.
   - **Resilience & NFRs**: Behavior under error/degraded conditions (e.g., `503` maintenance/feature toggles if in scope, third-party API timeouts, empty/offline states).

3. **Write test documentation**
   - Save to `docs/qa/test-plan.md` (project level) or `docs/qa/epics/<epic-slug>/test-cases.md` (epic level) via `write_file`.
   - Include a summary table: `TC ID | Linked US/FR | Category | Preconditions | Steps | Expected Result | Automated?`.
