# Scope — MVP (v0.1)

## In scope (v0.1)
### Core CRM
- Multi-tenant organizations (tenant isolation by `organization_id`)
- Users + memberships + RBAC (admin/manager/agent/viewer)
- Contacts (basic)
- Leads (basic lifecycle)
- Deals (pipeline stages)
- Tasks (follow-ups, due dates)
- Notes (attach to lead/deal)
- Audit log for create/update/delete on core entities

### API baseline
- Standard REST conventions (pagination/filter/search/order)
- Consistent error format

### Production baseline
- Docker + docker-compose for local dev
- PostgreSQL + migrations
- pytest test suite
- GitHub Actions: lint + tests

## Out of scope (v0.1)
- Real channel integrations (WhatsApp/DM/phone) — only architecture hooks
- AI/RAG response generation — only architecture hooks
- Accounting / project manager modules
- Advanced reporting/BI
- File uploads, media, voice processing
- Payments/subscriptions

## Definition of Done (v0.1)
- `docker compose up` brings the system up reliably
- Migrations apply cleanly on a fresh database
- Basic RBAC and tenant isolation are enforced and tested
- CI runs on every PR and blocks merge on failure