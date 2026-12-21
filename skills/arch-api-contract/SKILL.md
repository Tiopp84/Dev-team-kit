---
name: arch-api-contract
description: >-
  Define and keep synchronized the shared API Contract (docs/arch/api-contract.md
  or docs/arch/epics/<epic-slug>/api-contract.md) so Backend (dev-be), Frontend
  (dev-fe), and QA (qa-engineer) can work in parallel from a single source of
  truth.
---

# API Contract Specification

Follow this procedure after `docs/arch/system-design.md` and `docs/arch/erd.md` are confirmed (in either Project Baseline mode or Epic-specific mode).

## Steps

1. **Read upstream inputs**
   - Read `docs/arch/system-design.md`, `docs/arch/erd.md`, `docs/ba/brd.md`, and any target Epic spec (`docs/ba/epics/<epic-slug>/spec.md`, `user-stories.md`).

2. **Establish global API conventions**
   - Read [api-contract-template.md](./resources/api-contract-template.md).
   - Define consistent cross-cutting conventions:
     - Base URL & API versioning (e.g., `/api/v1`)
     - Authentication header / cookie mechanism
     - Standard success & error response envelope (`code`, `message`, `details`, `requestId`)
     - Standard error codes (including `401`, `403`, `404`, `409`, `422`, and `503` if maintenance/feature toggles are in scope)
     - Pagination, filtering, sorting, and timestamp format (ISO-8601 UTC).

3. **Specify endpoints grouped by module**
   - For each endpoint, document: Method + Path, Auth/Role required, Cross-cutting guards (if applicable, e.g., feature toggle / rate limit), Request params/body, Success response schema, and Key error cases.
   - Link each endpoint group back to its corresponding `FR-*` or `US-*` IDs.
   - Save project-wide contract to `docs/arch/api-contract.md` (or epic-specific contract to `docs/arch/epics/<epic-slug>/api-contract.md`) via `write_file` / `edit_file`.

4. **Verification checklist**
   - [ ] Every endpoint matches the entities/fields in `docs/arch/erd.md`.
   - [ ] Every endpoint specifies required permissions (RBAC) and module toggle key.
   - [ ] Error responses are explicit enough for `dev-fe` to render UI states and `qa-engineer` to write negative test cases.
