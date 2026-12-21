---
name: ba-plan-roadmap
description: >-
  Create a structured Business Analysis execution plan and documentation map
  from confirmed discovery findings. Supports Project Mode (docs/ba/plan.md,
  mapping epics and roadmap) and Feature/Epic Mode
  (docs/ba/epics/<epic-slug>/plan.md). Defines phases, MoSCoW priorities,
  deliverables, target doc paths, and open risks, then pauses for user approval.
---

# BA Plan & Documentation Map

Follow this procedure after `ba-discovery` (or when the user already has a discovery brief and wants a concrete analysis and documentation plan).

## Steps

1. **Load confirmed inputs**
   - Identify the active mode and base directory:
     - **Project Mode**: `<base>` = `docs/ba`
     - **Feature / Epic Mode**: `<base>` = `docs/ba/epics/<epic-slug>` (also read `docs/ba/discovery.md` / `docs/ba/plan.md` if present for parent alignment).
   - Read `<base>/discovery.md` via `read_file`. If critical inputs (objectives, scope, stakeholders) are missing, run `ba-discovery` first or ask targeted clarifying questions before planning.

2. **Right-size the documentation set**
   Match deliverables to the mode and complexity — do not bloat small features with unnecessary files:
   - **Project Mode (MVP / full app)**: `docs/ba/brd.md` (high-level) + `docs/ba/plan.md` listing prioritized Epics, each mapped to its own `docs/ba/epics/<epic-slug>/` folder for iterative deep-dives.
   - **Feature / Epic Mode (small feature)**: `<base>/user-stories.md` (+ lightweight flow sketch if needed).
   - **Feature / Epic Mode (standard / complex epic)**: `<base>/spec.md` + `<base>/user-stories.md` + `<base>/processes.md`.

3. **Build the BA plan & doc mapping**
   - Read [plan-template.md](./resources/plan-template.md).
   - Organize work into clear phases:
     1. **Discovery & Alignment** (resolve remaining `TBD` items).
     2. **Requirements & Process Modeling** (map each capability/epic to its target doc file).
     3. **Review & Handoff** (validation criteria for Architect / Dev / QA).
   - Prioritize capabilities/modules using **MoSCoW** (`Must` / `Should` / `Could` / `Won't`) and link every planned item back to a Business Objective (`OBJ-*`).
   - Save the plan to `<base>/plan.md` via `write_file` (or update via `edit_file`).

4. **Pause for user approval (Human-in-the-Loop)**
   - Present the proposed **Document Map** and **MoSCoW Priority** table to the user.
   - Ask the user to approve or adjust the scope, priorities, and target file structure before invoking `ba-map-docs`.
