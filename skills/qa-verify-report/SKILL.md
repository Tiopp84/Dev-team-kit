---
name: qa-verify-report
description: >-
  Write and run automated API/E2E/regression tests under tests/, verify
  implementation against docs/qa/ test cases and docs/arch/api-contract.md, and
  file structured, reproducible Bug Reports in docs/qa/bugs.md routed to dev-be
  or dev-fe.
---

# QA Verification & Bug Reporting

Follow this procedure when `dev-be` and/or `dev-fe` finish implementing an Epic or bug fix.

## Steps

1. **Load test cases & inspect implementation**
   - Read target test cases (`docs/qa/epics/<epic-slug>/test-cases.md` or `docs/qa/test-plan.md`) and `docs/arch/api-contract.md`.
   - Inspect existing automated test setup in `tests/`, `backend/`, and `frontend/`.

2. **Write & execute automated tests**
   - Add or update automated API/E2E tests in `tests/` matching the prioritized `TC-*` cases (including RBAC, boundary, and resilience/maintenance checks defined in `docs/qa/`).
   - Run the full relevant test suite via `run_command` and capture exact pass/fail counts and error traces.

3. **File structured Bug Reports (if any failures)**
   - Log each confirmed defect in `docs/qa/bugs.md` using `write_file` / `edit_file` with:
     - **Bug ID** (`BUG-001`, ...) & **Severity** (`Blocker` / `Critical` / `Major` / `Minor`)
     - **Owner**: `dev-be` or `dev-fe` (or `both`)
     - **Linked `TC-*` & `US-*` / `FR-*`**
     - **Exact Steps to Reproduce** (endpoint/payload or UI steps)
     - **Expected vs Actual Result** (include actual status code / error snippet)
     - **Status**: `Open` / `Fixed` / `Verified`

4. **Deliver QA Verdict**
   - Report actual pass/fail metrics (`Passed / Failed / Blocked`), list any `Blocker`/`Critical` bugs, and clearly state **PASS (Ready for Release)** or **FAIL (Returned to `dev-be` / `dev-fe`)**.
