# [Project / Epic Name] — API Contract

> **Status**: Draft / Approved
> **Version**: `v1`
> **Base Path**: `/api/v1`
> **Linked Docs**: [system-design.md](./system-design.md), [erd.md](./erd.md)

## 1. Global Conventions
- **Content-Type**: `application/json` (and `multipart/form-data` for image uploads)
- **Authentication**: [Bearer JWT / HttpOnly Cookie]
- **Timestamps**: ISO-8601 UTC (`2026-12-21T04:00:00Z`)
- **Pagination**: `?page=1&limit=20` → `{ "data": [...], "meta": { "page": 1, "limit": 20, "total": 100 } }`

### Standard Error Envelope
```json
{
  "error": {
    "code": "ERROR_CODE",
    "message": "Human-readable message",
    "details": {},
    "requestId": "req_..."
  }
}
```

### Standard Status & Error Codes
| HTTP | Code | Meaning |
|------|------|---------|
| `400` / `422` | `VALIDATION_ERROR` | Invalid input payload |
| `401` | `UNAUTHORIZED` | Missing or expired credentials |
| `403` | `FORBIDDEN` | Insufficient role/permission |
| `404` | `NOT_FOUND` | Resource does not exist |
| `409` | `CONFLICT` | State conflict (e.g., duplicate resource, invalid state transition) |
| `503` | `SERVICE_UNAVAILABLE` | Service or module temporarily unavailable / under maintenance |

## 2. Endpoints by Module

### Module: `[module-name]` (Linked: `FR-*`)
- **Guards / Feature Toggle (Optional)**: `[guard_or_module_key]`

#### `POST /api/v1/[resource]`
- **Purpose**: [Short description]
- **Auth / Roles**: [e.g., Authenticated Group Member]
- **Request Body**:
```json
{
  "field": "value"
}
```
- **Response `201 Created`**:
```json
{
  "data": {
    "id": "uuid"
  }
}
```
- **Error Cases**: `401`, `403`, `422` *(plus any domain/maintenance codes)*
