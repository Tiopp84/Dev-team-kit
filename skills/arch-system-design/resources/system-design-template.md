# [Project Name] — System Architecture Design

> **Status**: Draft / Approved
> **Tech Stack**: [tech-stack.md](./tech-stack.md)
> **Source BRD**: [brd.md](../ba/brd.md)
> **Last Updated**: [YYYY-MM-DD]

## 1. Architectural Goals & Constraints
- **Target Scale**: [From `docs/ba/brd.md` NFRs, or `TBD`]
- **Quality Attributes**: Availability, Security, Maintainability, Mobile-ready APIs
- **Key Constraints**: [From discovery/BRD or `TBD`]

## 2. High-Level Architecture Diagram
```mermaid
flowchart LR
    Client["Web App (v1) / Mobile App (v2)"] --> API["Backend API"]
    API --> DB[("Primary Database")]
    API --> Storage[("Object Storage (if applicable)")]
```

## 3. Module Boundaries & Folder Architecture
| Module | Responsibility | Linked Epics / FRs | Feature Toggle / Guard (Optional) |
|--------|----------------|--------------------|--------------------|
| `auth` | Authentication & session | `user-auth` | *(Always on)* |

## 4. Security, Auth & RBAC Design
- **Authentication**: [Chosen auth flow from `docs/ba/brd.md` & `tech-stack.md`]
- **Authorization (RBAC)**: [System roles vs Group roles enforcement]
- **Data & Upload Security**: [File type/size validation, rate limiting, secret handling]

## 5. Cross-Cutting Mechanisms (Feature Toggles / Rate Limiting / Async Jobs)
- [Document only mechanisms required by `docs/ba/brd.md`; omit unused sections]

## 6. Scalability, Availability & Observability
- **Performance & Caching**: [Indexes, caching strategy]
- **Logging & Audit Trail**: [Structured logs & audit events]
- **Backup & Recovery**: [Strategy or `TBD`]

## 7. Open Technical Questions (`TBD`)
- [ ] [Question]
