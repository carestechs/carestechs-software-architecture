---
category: api
stack: any
status: Active
requires:
  - adrs/deployment/queue-based-decoupling.md
conflicts_with: []
last_reviewed: 2026-07-31
---

# External Provider Bridge Module

## Decision
All integration with a third-party platform API (messaging provider, payment processor, social API) is isolated in a single Bridge module — the ONLY module allowed to call the provider's endpoints. Egress: core modules enqueue provider-neutral messages; Bridge workers consume the queue and translate to provider API calls. Ingress: provider webhooks land on a thin Bridge HTTP endpoint that validates the signature (HMAC), normalizes payloads into internal contracts, and fans out via queues. Provider credentials, token refresh, and provider-state caches are owned by Bridge.

## Rationale
- Third-party APIs version, rate-limit, and reshape payloads on their own schedule. One egress point means one place absorbs that churn; core modules speak stable internal DTOs and survive provider API upgrades untouched.
- Queue decoupling on both directions makes provider latency and rate limits invisible to request paths, and gives retries/DLQs for free at the integration boundary — the least reliable part of the system.
- Signature validation before parsing is the webhook security boundary: unauthenticated payloads never reach deserialization, let alone business logic.
- Production lessons encoded here: provider-state caches (connection registrations, template approval status) need explicit TTL semantics that fail OPEN into a provider lookup — a cache miss must never drop a webhook; and cached provider status drifts, so a reconciliation path (scheduled or webhook-driven) must exist for every cached status field.
- Alternatives considered: each module calls the provider directly (rejected — N copies of auth, retries, and payload churn; impossible to rate-limit coherently), a shared HTTP client library (rejected — couples every module to provider payload shapes at compile time even if the transport is shared).

## Constraints (non-negotiable for AI)
- ONLY Bridge projects may reference the provider's SDK or call its endpoints. A provider URL or SDK type appearing in any other module is a defect.
- Webhook handlers MUST validate the provider's signature (HMAC or equivalent) before any parsing or persistence. Invalid signatures are rejected without side effects.
- Acknowledge before acting. The webhook endpoint does three things and nothing else: it checks the signature, writes the raw notification durably in one step (one queue send or one insert), and answers `200`. Parsing, normalizing, lookups, provider calls and fan-out happen in a Bridge worker behind that write. The profile states the deadline for the answer: providers send again what is not acknowledged within seconds.
- A provider delivers the same notification more than once. The event ID of a provider notification is derived from the provider's own identifier plus the kind of notification (the message id for a message; the message id and the status value for a status) and rides the envelope on every hop, so that consumers deduplicate on it (`idempotent-queue-consumers.md`). NEVER mint a fresh ID for each delivery.
- Notifications arrive out of order. A status is applied only when it is further along than the one stored (sent, delivered, read; failed replaces any), and one conversation's messages are ordered by the provider's timestamp, not by arrival.
- A webhook carries no token. Its tenant is resolved from the provider account identifier in the signature-checked body, through a routing table owned by Bridge. That table is deliberate global data. An identifier it does not know is acknowledged and set aside, never guessed.
- Normalize at the edge: provider payload shapes MUST NOT cross out of Bridge — fan-out messages carry internal contracts only.
- Provider identifiers preserved for correlation (external message IDs, business account IDs) are carried as opaque strings on internal contracts — never re-parsed downstream.
- Provider-state caches MUST have explicit TTL and staleness semantics that fail open to a provider lookup, plus a reconciliation path for status drift. NEVER treat a cache miss as "does not exist".
- Provider credentials live in the secrets store and are read only by Bridge components.
