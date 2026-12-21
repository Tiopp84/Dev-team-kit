---
name: ba-discovery
description: >-
  Conduct structured requirements discovery interviews with the user/stakeholders
  to capture business domain, objectives, stakeholders, scope boundaries, pain
  points, and constraints. Supports both Project Mode (docs/ba/discovery.md) and
  Feature/Epic Mode (docs/ba/epics/<epic-slug>/discovery.md). Use at the start
  of a new initiative or when scoping a specific feature/epic.
---

# BA Discovery (Stakeholder Interview & Context Gathering)

Follow this procedure to interview the user systematically before planning or writing specifications. Never assume unstated context or fabricate data.

## Operating Modes

Determine the target root before interviewing (confirm with the user if unclear):
- **Project Mode** (whole app / MVP from scratch): output goes to `docs/ba/discovery.md`.
- **Feature / Epic Mode** (single feature or epic): output goes to `docs/ba/epics/<epic-slug>/discovery.md` (lowercase kebab-case slug, e.g., `user-auth`).

## Steps

1. **Check existing context first**
   - Use `run_command` (e.g., `find docs/ba -maxdepth 3` or `ls`) and `read_file` to inspect any existing docs.
   - In **Feature / Epic Mode**, read project-level `docs/ba/discovery.md`, `docs/ba/plan.md`, or `docs/ba/brd.md` if they exist so you inherit shared domain/stakeholder context and avoid re-asking known questions.
   - Summarize what you already found and ask the user to confirm before digging into gaps.

2. **Run a structured, bite-sized interview**
   Ask focused questions grouped into 2–3 short rounds (avoid dumping 20 questions at once):
   - **Round 1 — Vision & Problem**:
     - Business domain & core problem / opportunity (what are we building and why?)
     - Target users / key stakeholders (who uses it, who approves it, who is impacted?)
     - Primary success criteria / KPIs (how do we know it succeeded?)
   - **Round 2 — Scope & Workflow**:
     - Core features / main user journeys (what must exist in v1?)
     - Explicit out-of-scope items (what are we NOT building right now?)
     - Current-state ("As-Is") process and biggest pain points or bottlenecks.
   - **Round 3 — Constraints & Inputs**:
     - Technical, budget, timeline, compliance, or integration constraints.
     - Existing documents, legacy systems, or data sources to reference.
     - Preferred documentation language (e.g., Vietnamese or English).

3. **Apply Human-in-the-Loop Pause Criteria**
   Stop and clarify explicitly before finalizing if:
   - Scope boundaries are still ambiguous or contradictory.
   - Stakeholders or requirements conflict without a resolution path.
   - Sensitive PII or confidential business data appears in inputs (confirm before writing verbatim).

4. **Write confirmed discovery findings**
   - Read [discovery-template.md](./resources/discovery-template.md).
   - Populate it using **only confirmed information** from the interview and reviewed files. Mark unknown items as `TBD` and unconfirmed assumptions explicitly. In **Feature / Epic Mode**, link to the parent project objective (`OBJ-*`) if one exists and omit redundant project-wide background.
   - Save to the mode's target path (`docs/ba/discovery.md` or `docs/ba/epics/<epic-slug>/discovery.md`) via `write_file` (or update via `edit_file`).

5. **Confirm & hand off**
   - Present a concise summary of the saved `discovery.md` and list any remaining `TBD` items.
   - Ask the user to confirm before moving to the `ba-plan-roadmap` skill.
