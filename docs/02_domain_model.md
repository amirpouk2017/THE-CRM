# Domain Model (v0.1)

## Tenancy

All business entities are strictly scoped to an `organization_id`.

No read/write operation is allowed without tenant scoping.

Users do NOT directly belong to an organization.
Tenant context is derived from Membership (user ↔ organization).

The "active organization" is determined at request time and must always be enforced at query level.

---

## Entities (MVP)

### Organization
Represents a tenant/company/workspace.

---

### User
Authentication identity (email/password).
A user can belong to multiple organizations via Membership.

---

### Membership
Links a user to an organization with a role.

Constraint:
- unique(user_id, organization_id)

Role is defined at this level.

---

### Contact
A person or company the organization interacts with.

Fields (MVP):
- full_name (required)
- phone (optional)
- email (optional)
- owner_user_id (optional)
- organization_id (required)

---

### Lead
A sales/support lead.

May be tied to a Contact or exist independently.

Fields (MVP):
- status (enum: new, contacted, qualified, lost)
- source (optional)
- owner_user_id
- contact_id (optional)
- organization_id (required)

---

### Deal
A revenue opportunity tracked in a pipeline.

Fields (MVP):
- title
- amount (optional)
- stage (enum: prospecting, negotiation, won, lost)
- owner_user_id
- lead_id (optional)
- organization_id (required)

---

### Task
Follow-up action (call, message, meeting).

In v0.1:
- Task may optionally be linked ONLY to a Lead.
- No polymorphic targets in v0.1.

Fields (MVP):
- title
- due_at (datetime)
- status (todo, done)
- assigned_to_user_id
- lead_id (optional)
- organization_id (required)

---

### Note
Free text note attached to a Lead or Deal (v0.1 only).

Fields:
- body
- author_user_id
- lead_id (optional)
- deal_id (optional)
- organization_id (required)

Only one of lead_id or deal_id should be set.

---

### AuditLog
Tracks important changes.

Fields:
- organization_id
- actor_user_id
- action (create/update/delete)
- entity_type
- entity_id
- before (optional json)
- after (optional json)
- created_at

---

## Relationships (High-Level)

- Organization 1..N Membership
- User 1..N Membership
- Organization 1..N Contact
- Organization 1..N Lead
- Organization 1..N Deal
- Organization 1..N Task
- Organization 1..N Note
- Organization 1..N AuditLog

- Lead -> optional Contact
- Deal -> optional Lead
- Task -> optional Lead
- Note -> Lead OR Deal

---

## Future Domain Extensions (Not in v0.1)

### Messaging Layer
- Conversation
- ChannelMessage
- ConversationParticipant
- MessageDeliveryStatus

### AI Layer
- AIResponseDraft
- KnowledgeBaseDocument
- RetrievalResult

### ML Layer
- Segment
- Tag
- CustomerScore

### Plugin Modules
- Accounting
- Project Manager
- HR