# API Conventions (v0.1)

## Base
- API is versioned: `/api/v1/...`
- JSON request/response only

## List endpoints
- Pagination: `?limit=20&offset=0`
- Search: `?q=...` (applies to name/email/phone where relevant)
- Ordering: `?order_by=created_at` or `?order_by=-created_at`
- Filtering: `?status=...&owner_id=...` (per resource)

## Error format (MVP)
- 400 validation error: JSON body with field errors
- 401 unauthenticated
- 403 forbidden (RBAC / ownership / tenant scope)
- 404 not found (used when resource is outside tenant scope to avoid leaking existence)

## Idempotency (future)
- For webhooks and message ingestion, idempotency keys will be required (not in v0.1).