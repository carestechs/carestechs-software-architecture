---
category: database
stack: any
status: Active
requires: []
conflicts_with: []
last_reviewed: 2026-11-29
---

# Connection Budget for the Relational Database

## Decision
The relational database's connection limit is a budget that the system's processes share, and the budget is written down: every process type declares the most connections one copy may hold and the most copies that may run, and the sum stays below the database's limit with a stated reserve. Serverless functions reach the database only through a pooling proxy, with their concurrency capped.

## Rationale
- Compute scales by adding copies, and each copy brings its own pool. Nothing but a rule stops the sum from passing what the database can hold. Production evidence (audit of 2026-11-29): in a serverless platform of a couple of hundred functions serving tens of requests a second, the connections its functions held were the first limit the system met, while its compute stayed far below what it was allowed. A pooling proxy that is a convention, and not the only way in, ends up carrying a small share of the connections.
- A driver's default pool (100 for Npgsql) is sized for one process talking to one database. Ten process types at two copies each is 2,000 allowed connections before anyone has chosen a number.
- Alternatives considered: raising the database's connection limit (rejected: each connection costs memory, which is what ran out), a bigger instance (treats the symptom and moves the cliff), leaving pools to driver defaults (rejected: the failure above).

## Constraints (non-negotiable for AI)
- Every connection string MUST set its maximum pool size explicitly. NEVER rely on the driver's default. A process whose connection string has no explicit pool size fails to start.
- The architecture document MUST carry the budget as a table: for each process type, connections per copy, the most copies, and their product; the total; the database's limit; and the reserve kept for migrations and operators (at least 10%). A change that adds a process type or raises a copy count updates the table in the same change.
- Serverless functions MUST reach the relational database only through a pooling proxy, with one connection per function copy. The database's network rules admit the proxy and nothing else, so that a direct connection is impossible rather than discouraged.
- Every function that opens the database MUST have its concurrency capped (reserved or maximum concurrency), and every queue trigger a maximum concurrency. The budget table uses those numbers.
- A process that does not need the relational database MUST NOT be given a connection string to it.
- Alarm on connections above 80% of the limit, and on any swap use by the database.
