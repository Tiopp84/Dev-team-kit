---
name: ux-screen-spec
description: >-
  Transform confirmed BA requirements and user stories into User Flows (Mermaid)
  and detailed Screen/Wireframe Specs (docs/design/screens.md or
  docs/design/epics/<epic-slug>/screens.md), covering layout, interactions,
  mobile responsiveness, and all UI states for dev-fe.
---

# UX User Flows & Screen Specifications

Follow this procedure after `docs/design/design-system.md` is approved (works in Project Overview mode `docs/design/screens.md` or Epic Mode `docs/design/epics/<epic-slug>/screens.md`).

## Steps

1. **Read upstream inputs**
   - Read `docs/design/design-system.md`, `docs/ba/brd.md`, `docs/ba/processes.md`, and the target Epic's `spec.md` / `user-stories.md` (if in Epic Mode).
   - Also check `docs/arch/api-contract.md` if available so UI fields and error states align with backend contracts.

2. **Map Navigation & User Flows**
   - Draw clean Mermaid `flowchart LR` / `flowchart TD` diagrams showing screen-to-screen navigation, role-based visibility (matching RBAC in `docs/ba/brd.md`), and key entry points.

3. **Specify each Screen clearly**
   For every screen, document:
   - **Screen ID & Route** (e.g., `SCR-01`, `/<resource>/:id`) + Linked `FR-*` / `US-*`.
   - **Layout & Information Hierarchy** (ASCII wireframe or structured section breakdown for Desktop & Mobile, respecting F-pattern and left-side bias).
   - **Primary & Secondary Actions** (CTA placement, confirmation dialogs for destructive actions).
   - **Complete UI States**:
     - *Default / Populated*
     - *Loading* (skeleton layout)
     - *Empty* (clear message + primary CTA)
     - *Error / Validation* (inline field errors + retry action)
     - *Permission Denied / Service Unavailable* (graceful notice for `403` / `503` states defined in `docs/arch/api-contract.md`)
   - **Responsive & Accessibility Notes** (keyboard tab order, touch targets, sticky CTA on mobile if needed).

4. **Save & verify**
   - Save via `write_file` / `edit_file` to `docs/design/screens.md` (overview) or `docs/design/epics/<epic-slug>/screens.md`.
   - Confirm every `US-*` acceptance criterion has a matching UI interaction and state.
