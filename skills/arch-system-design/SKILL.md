---
name: arch-system-design
description: >-
  Design the system architecture (docs/arch/system-design.md) and database
  schema / ERD (docs/arch/erd.md) from confirmed BA requirements and approved
  Tech Stack. Covers module boundaries, RBAC security, module-level feature
  toggles, observability/logging, media handling, and scalability.
---

# System Architecture & Database Design (ERD)

Follow this procedure after `docs/arch/tech-stack.md` is approved (or when designing architecture for a specific Epic under `docs/arch/epics/<epic-slug>/`).

## Steps

1. **Load confirmed inputs**
   - Read `docs/ba/brd.md`, `docs/ba/processes.md`, `docs/arch/tech-stack.md`, and any relevant Epic specs in `docs/ba/epics/`.
   - Identify every `FR-*` and `NFR-*` that impacts data models, security, availability, or integration.

2. **Design System Architecture (`docs/arch/system-design.md`)**
   - Read [system-design-template.md](./resources/system-design-template.md).
   - Produce valid Mermaid diagrams (`flowchart TD` / `flowchart LR` / `sequenceDiagram` — quote labels containing parentheses or special characters) showing:
     - High-level component & deployment topology (Web Client → API Server → DB / Cache / Object Storage / External Services).
     - **Module Boundaries**: Clean modular structure (e.g., Modular Monolith for MVP that can scale horizontally to meet `NFR-*` targets).
     - **Cross-Cutting Controls (if required by BRD)**: Middleware/guard design for capabilities such as feature toggles / module maintenance mode, rate limiting, or multi-tenancy.
     - **Auth & RBAC Model**: Authentication flow and role/permission boundaries matching the RBAC matrix in `docs/ba/brd.md`.
     - **Observability & Audit Logging**: Structured logging and audit trail strategy supporting operations and admin visibility.
     - **Media & Data Security**: Safe upload validation (MIME/size/content) and controlled access when file/media storage is in scope.
   - Save to `docs/arch/system-design.md` via `write_file`.

3. **Design Database Schema & ERD (`docs/arch/erd.md`)**
   - Produce a valid Mermaid `erDiagram` covering all v1 entities and relationships (with extensibility hooks for v2+ features like Chat/Blogs without overbuilding v1 tables).
   - Document key tables, primary/foreign keys, critical indexes (aligned with target scale and main query patterns), unique constraints, and soft-delete / audit timestamp conventions (`created_at`, `updated_at`).
   - Save to `docs/arch/erd.md` via `write_file`.

4. **Verify & pause for review**
   - Check that every `FR-*` and `NFR-*` in `docs/ba/brd.md` is supported by the architecture and schema.
   - Present a concise summary of `system-design.md` and `erd.md` to the user for confirmation before generating `docs/arch/api-contract.md`.
