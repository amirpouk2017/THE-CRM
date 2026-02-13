# Roles & Permissions (v0.1)

## Roles
- admin: full control within an organization, manages users/memberships
- manager: manages CRM data, can assign owners, visibility across org
- agent: works on assigned/owned items, limited visibility
- viewer: read-only access

## Ownership rules (MVP)
- For Lead/Deal/Task, an `owner` or `assigned_to` exists.
- Agents can only access items they own/are assigned to (unless explicitly broadened later).

## Access matrix (MVP)
Legend: R=read, C=create, U=update, D=delete

### Contacts
- admin: R C U D
- manager: R C U D
- agent: R C U D (only within org; optional ownership restriction later)
- viewer: R

### Leads / Deals / Tasks / Notes
- admin: R C U D
- manager: R C U D
- agent: R C U D (only owned/assigned)
- viewer: R

### Memberships (org user management)
- admin: R C U D
- manager/agent/viewer: none