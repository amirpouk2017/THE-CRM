# System Architecture (v0.1)

## Layers
- Frontend (SPA, consumes API)
- Backend (Django modular monolith)
- PostgreSQL
- Future: message brokers, AI workers

## Backend structure
- core (shared abstractions)
- crm (domain logic)
- channels (connectors - future)
- ai (RAG service - future)

## Infra
- Dockerized local environment
- Compose-managed services
- CI via GitHub Actions

## Architectural Style
- Modular Monolith
- API-first
- Human-in-the-loop AI