---
name: arch-tech-stack
description: >-
  Evaluate and propose Tech Stack options (Frontend, Backend, Database, Storage,
  Auth, Hosting, Third-party services) based on confirmed BA requirements and
  NFRs, pause for user approval, and document confirmed choices in
  docs/arch/tech-stack.md and Architecture Decision Records (ADRs).
---

# Architecture Tech Stack Evaluation & ADRs

Follow this procedure before designing detailed schemas or APIs so the team aligns on a single, pragmatic Tech Stack.

## Steps

1. **Read upstream Source of Truth**
   - Read `docs/ba/discovery.md`, `docs/ba/plan.md`, and `docs/ba/brd.md` (follow the active `docs-convention` rule).
   - Extract key architectural drivers from `docs/ba/`: target scale (`NFR-*`), platform roadmap (Web, Mobile, APIs), quality attributes (Availability, Security, Maintainability), and third-party integrations (auth providers, maps, payments, file/media storage, notifications, etc.).

2. **Prepare 2–3 pragmatic Tech Stack options**
   - Always include **1 Recommended option** optimized for maintainability, fast MVP delivery, low operational overhead, and future Mobile App API reuse.
   - Compare options concisely across:
     - Frontend (Web) & future Mobile reuse strategy
     - Backend & API style
     - Database & Caching
     - File / Object Storage (if media/file uploads are in scope)
     - Authentication & Third-Party Integrations required by `docs/ba/brd.md`
     - Deployment / Hosting & estimated cost tier (flag external pricing as reference or `TBD` — never fabricate numbers).

3. **Pause for user approval (Human-in-the-Loop)**
   - Present the comparison table and clear recommendation to the user.
   - Explicitly flag any third-party services with potential cost (e.g., maps/location APIs, payment gateways, object storage, managed DB/cache) and ask the user to confirm their preferred stack or any constraints (e.g., preferred programming language).

4. **Document confirmed Tech Stack & ADRs**
   - Once approved, write `docs/arch/tech-stack.md` via `write_file` (Status: `Approved`).
   - For major architectural choices, read [adr-template.md](./resources/adr-template.md) and record concise ADRs in `docs/arch/adr/ADR-001-<slug>.md` (or a consolidated ADR section in `docs/arch/tech-stack.md` for small teams).
   - Hand off cleanly to `arch-system-design`.
