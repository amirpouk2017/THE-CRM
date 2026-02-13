# THE CRM — Overview

## What this project is
A multi-tenant CRM with an omnichannel customer inbox (WhatsApp / DM / website chat / phone) and an AI assistant (RAG) to suggest replies. The system is designed to be extensible: accounting, project management, and other modules can be added later.

## Primary outcomes
- Keep a single source of truth for customers, leads, deals, and follow-ups
- Handle inbound/outbound conversations in one inbox (channel connectors)
- Provide AI-assisted replies (RAG) with citations, human-in-the-loop
- Enforce access control (RBAC) and tenant isolation
- Be production-ready: Dockerized, tested, CI-enabled, auditable

## Target users
- Sales agents / support agents
- Managers (assignment + visibility)
- Admins (tenant setup + user management)

## Guiding principles
- MVP first, production-grade baseline
- Human-in-the-loop for AI replies (no auto-send in v0.x)
- Plugin-style boundaries for channels and future modules
- Security, auditability, and data isolation are non-negotiable