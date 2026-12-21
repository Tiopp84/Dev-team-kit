---
name: ba-map-docs
description: >-
  Generate and keep synchronized structured Business Analysis documents (BRD /
  Epic Spec, User Stories, and As-Is/To-Be Process Diagrams) from confirmed
  discovery findings and an approved BA plan. Supports both Project Mode
  (docs/ba/) and Feature/Epic Mode (docs/ba/epics/<epic-slug>/), ensuring
  MoSCoW prioritization, measurable acceptance criteria, and traceability.
---

# BA Map to Docs (Generate & Sync Specifications)

Follow this procedure to transform confirmed discovery findings and an approved plan into clean, traceable specification files under either `docs/ba/` (**Project Mode**) or `docs/ba/epics/<epic-slug>/` (**Feature / Epic Mode**).

## Steps

1. **Verify prerequisites**
   - Determine `<base>` (`docs/ba` for Project Mode, or `docs/ba/epics/<epic-slug>` for Feature / Epic Mode).
   - Read `<base>/discovery.md` and `<base>/plan.md` via `read_file` (in Feature / Epic Mode, also read `docs/ba/discovery.md` or `docs/ba/brd.md` if present to keep IDs and objectives aligned).
   - Confirm that the plan has been approved by the user. If any `Must`-have requirement still has an unresolved conflict or missing scope boundary, pause and ask the user first.

2. **Generate or update each planned document**
   Only create the files listed in the approved `<base>/plan.md` (omit sections that do not apply rather than padding with placeholders):

   - **BRD / Epic Spec (`docs/ba/brd.md` in Project Mode, or `<base>/spec.md` in Feature / Epic Mode)**:
     - Read [brd-template.md](./resources/brd-template.md). In Feature / Epic Mode, omit project-wide boilerplate and focus on epic scope, `FR-*` / `NFR-*`, edge cases, and dependencies.
     - Assign stable IDs (`FR-1`, `FR-2`, `NFR-1`, `NFR-2`; or scoped prefixes like `AUTH-FR-1` when multiple epics coexist).
     - Every requirement must have: **MoSCoW priority**, **named stakeholder owner**, **measurable acceptance criterion**, and **traceability link** (`OBJ-*`).
     - Write `TBD` for undefined metrics or unconfirmed ROI figures — never fabricate numbers.

   - **User Stories (`<base>/user-stories.md`)**:
     - Read [user-story-template.md](./resources/user-story-template.md).
     - Group stories under Epics and link each story (`US-1`, `US-2`, ...) to its parent `FR-*` and `OBJ-*`.
     - Write concrete **Given / When / Then** acceptance criteria (include happy path + key edge/error cases).

   - **Process Diagrams (`<base>/processes.md`)**:
     - Always document **Current State (As-Is)** before **Future State (To-Be)** when analyzing an existing process.
     - Use valid Mermaid diagrams (`flowchart TD` / `flowchart LR` with subgraphs for swimlanes, or `sequenceDiagram` for cross-actor/system handoffs). Quote labels containing special characters like parentheses.

3. **Maintain consistency & traceability**
   - Use `write_file` for new docs and `edit_file` for incremental updates when requirements evolve.
   - Update the status column in `<base>/plan.md` (and in parent `docs/ba/plan.md` if completing an epic from the project roadmap).

4. **Run the verification checklist before reporting**
   - [ ] Every `FR-*` / `NFR-*` links to an `OBJ-*` in discovery.
   - [ ] Every User Story links to an `FR-*` and has testable Given/When/Then criteria.
   - [ ] No fabricated KPIs, ROI figures, or unconfirmed assumptions presented as facts.
   - [ ] Report actual counts of documented requirements, stories, and processes from this session.
