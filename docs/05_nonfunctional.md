# Non-Functional Requirements (v0.1)

## Environment
- Dockerized local development
- PostgreSQL as the only database (no SQLite for dev)
- Migrations required for every schema change

## Security baseline
- Secrets via environment variables only
- Tenant isolation enforced at query level
- CSRF/CORS strategy defined when auth strategy is finalized
- Security headers (baseline) planned for reverse proxy (later hardening)

## Observability baseline
- Structured logging (at least consistent format)
- Health endpoint for container healthchecks

## Quality gates
- pytest test suite runs locally and in CI
- Linting/formatting enforced via CI