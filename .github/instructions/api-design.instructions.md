---
description: "API design rules for Java interfaces. Use when designing or reviewing API contracts and repository interfaces."
---
# API Design Rules

## Base URL
`/api/v1`

## Response Format
JSON

## Authentication
JWT in Authorization Header

## Versioning
Path based (`/v1/...`)

## HTTP Methods

| Method | Operation | Success Status |
|---|---|---|
| GET | List (200), Retrieve (200) | 200 |
| POST | Create | 201 |
| PUT/PATCH | Update | 200 |
| DELETE | Remove | 204 |

## Error Handling
- **code:** HTTP status code
- **message:** String description
- **errors:** Array of field-specific errors (optional)

## Interface Rules
- All API interfaces in the `api/` layer
- CRUD operations: `create`, `get`, `getAll`, `update`, `delete`
- Every method signature: `returnType methodName(params..., Long userId)`
- Repository interface extends no framework — pure Java
- Service interface (`{Entity}API`) defines orchestration contract
- Validator interface defines validation contract
- Auth interface defines authorization contract
- No DTOs — use Entity from `core/` directly
