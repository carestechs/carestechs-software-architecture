---
category: database
stack: any
status: Active
requires: []
conflicts_with: []
last_reviewed: 2026-11-29
---

# Standby and Tested Restore for the Production Database

## Decision
A production relational database has a standby in another failure domain that takes over without a person rebuilding anything, and a restore from backup that has actually been carried out. Environments that are not production may drop the standby, and say so.

## Rationale
- Every module, queue consumer and screen depends on the relational database. While it is the only copy, its failure is the whole system's failure for as long as a rebuild takes.
- A backup that has never been restored is a hope. The first restore is where missing permissions, extension versions and the real duration are found, and that must not happen during an outage.
- Alternatives considered: backups only (rejected for production: recovery takes hours and loses what came after the last backup), a standby in the same failure domain (rejected: it shares the failure), multi-writer clusters (rejected at this scale: conflict handling for no needed capacity).

## Constraints (non-negotiable for AI)
- Production MUST run one primary and at least one standby in a different availability zone or host, with automatic failover: a managed service's multi-zone option, or streaming replication with a failover manager when self-hosted. The application reaches the database by a name that follows the failover, NEVER by a host address.
- Backups MUST be continuous, with point-in-time recovery. The retention period is stated in the architecture document.
- A restore into a scratch environment MUST be carried out before first production use and at least twice a year. Its date and duration are recorded in the repository.
- The application MUST tolerate a failover: connections are retried with backoff, and no request path assumes that a connection survives.
- Staging and development MAY run without a standby. The difference is listed with the environment's other deliberate differences (`staging-cost-tradeoffs.md` where that ADR applies).
