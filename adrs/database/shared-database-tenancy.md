---
category: database
stack: any
status: Active
requires: []
conflicts_with:
  - adrs/database/database-per-tenant.md
last_reviewed: 2026-11-29
---

# Shared-Database Tenancy with Row-Level Security

## Decision
All tenants share one relational database. Every tenant-owned table carries the tenant's id, the database itself refuses rows of another tenant through row-level security, and the tenant of a unit of work comes from a validated source and is set once, at its start.

## Rationale
- A database per tenant buys the strongest isolation and pays for it in the scarcest resource: a connection belongs to one database, so pools cannot be shared across tenants, and migrations and outbox drains run once for each tenant. Production evidence (audit of 2026-11-29): a platform of many small tenants, with a few thousand users in all, kept every tenant on one modest database instance, and the first limit it met was the number of connections, not the size of the data.
- The classic objection to a tenant column, that one missed filter is a data breach, is answered by having the database enforce the filter: under row-level security a query that forgets the tenant returns nothing, not everything.
- Alternatives considered: `database-per-tenant.md` (right when tenants contractually need their own database, backup, deletion or region; wrong as the default for many small tenants), a schema per tenant (rejected: the migration and pool problems of a database per tenant with weaker isolation), a tenant filter in application code only (rejected: the missed-filter breach).

## Constraints (non-negotiable for AI)
- Every tenant-owned table MUST have a non-null tenant id column that is part of every unique constraint and foreign key (`unique (tenant_id, id)`, references as `(tenant_id, x_id)`), so that a row cannot point into another tenant.
- Row-level security MUST be enabled and forced on every tenant-owned table, with one policy that compares the tenant id with a setting of the current transaction. The application's database role is not the tables' owner and cannot bypass the policy.
- The tenant MUST be set once for each unit of work, inside its transaction and before its first query, from a validated source: a token claim, queue message metadata stamped by a trusted producer, or a provider account identifier resolved through the Bridge's routing table (`external-provider-bridge.md`). NEVER from a client-controlled field.
- Work across tenants (a scheduler looking for due work, an operator's report) MUST go through a small, named set of database functions or a separate role, listed in the architecture document. Nothing else reads across tenants.
- A test MUST fail for any tenant-owned table without the policy, and each kind of operation has a test with a second tenant's row that must stay invisible.
