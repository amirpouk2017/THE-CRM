# Milestones

## M0 — Repository & Documentation Baseline
- docs folder populated
- branching and PR workflow defined
- architecture direction clarified

---

## M1 — Backend Infrastructure Baseline
- Django project created
- PostgreSQL configured
- Docker + docker-compose working
- Migrations apply cleanly
- Health endpoint available

---

## M1.1 — Frontend Scaffold (Optional)
- Empty SPA scaffold
- Calls backend health endpoint
- No business logic yet

---

## M2 — Core CRM Domain (MVP)
- Models implemented (org/user/membership/contact/lead/deal/task/note/audit)
- Tenant isolation enforced
- RBAC implemented
- CRUD endpoints available
- Basic filtering/search/pagination
- Tests for isolation + permissions

---

## M3 — CI Baseline
- GitHub Actions runs lint + tests
- PR blocked on failure
- Optional Docker build step

---

## Post v0.1

### M4 — Omnichannel Inbox
- Conversation model
- Channel connectors (one channel first)
- Message ingestion pipeline

### M5 — AI (Human-in-the-loop)
- RAG suggested reply
- Citation support
- No auto-send in this phase

### M6 — ML Segmentation
- Customer tagging
- Basic scoring/classification

### M7 — Modular Extensions
- Accounting module
- Project manager module
- Plugin boundary enforcement