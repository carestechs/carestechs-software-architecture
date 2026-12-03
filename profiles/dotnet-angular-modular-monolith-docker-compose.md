# Stack Profile: .NET + Angular Modular Monolith (Docker Compose)

**Status:** Active
**Assumes:** .NET 10+, Angular 20+, PostgreSQL, EF Core, Tailwind CSS 4+, Docker 24+, Docker Compose v2+

## Golden Skeleton

A buildable reference instance of this profile lives at
`skeletons/dotnet-angular-modular-monolith-docker-compose/`. CI builds and tests it — solution
build with enforcement analyzers as errors, xUnit tests against a real PostgreSQL, Angular
production build, and Docker images — on every push and pull request.

## Overview

A curated set of ADRs for building a modular monolith backend with an Angular SPA frontend, deployed via Docker Compose. ADRs are categorized by how essential they are to the stack's coherence.

The tiers encode a growth path, not just importance: the **Required** tier is the day-one modular monolith (one deployable, one database, service layer, boundaries enforced at compile time). The **Recommended** tier carries the production-hardening rung — queued side effects with at-least-once discipline (DLQs, idempotency, correlation IDs), a transactional outbox for must-not-be-lost events, and mechanically enforced module boundaries (a PostgreSQL schema per module, one facade interface per consumed module). Adopt those as the pain arrives — slow work inside requests, side effects lost on crashes, boundary drift under team growth — without changing profile or deployment model.

---

## Solution Structure

```
MyApp/
├── MyApp.sln
├── Dockerfile                              # Backend multi-stage build (dotnet/sdk → dotnet/aspnet)
├── .dockerignore                           # Build context exclusions
├── docker-compose.yml                      # Dev: PostgreSQL only
├── docker-compose.prod.yml                 # Prod: API + frontend on shared infra network
├── .env.example                            # Dev environment variable template
├── .env.production.example                 # Prod environment variable template
│
├── src/
│   ├── MyApp.Api/                          # Thin API host (composition root)
│   │   ├── Program.cs                      # DI registration, middleware, pipeline
│   │   ├── appsettings.json
│   │   └── MyApp.Api.csproj                # References all module projects
│   │
│   ├── MyApp.Contracts/                    # Shared interfaces and DTOs for cross-module communication
│   │   ├── ICatalogService.cs
│   │   ├── IIdentityService.cs
│   │   └── MyApp.Contracts.csproj
│   │
│   ├── MyApp.Modules.Catalog/             # Example feature module
│   │   ├── Controllers/
│   │   │   └── CatalogController.cs
│   │   ├── Services/
│   │   │   ├── ICatalogService.cs
│   │   │   └── CatalogService.cs
│   │   ├── Entities/
│   │   │   └── Product.cs
│   │   ├── DTOs/
│   │   │   ├── ProductDto.cs
│   │   │   └── CreateProductRequest.cs
│   │   ├── CatalogDbContext.cs
│   │   ├── CatalogModuleExtensions.cs      # AddCatalogModule()
│   │   └── MyApp.Modules.Catalog.csproj
│   │
│   └── MyApp.Modules.Identity/            # Another feature module (same structure)
│       ├── Controllers/
│       ├── Services/
│       ├── Entities/
│       ├── DTOs/
│       ├── IdentityDbContext.cs
│       ├── IdentityModuleExtensions.cs     # AddIdentityModule()
│       └── MyApp.Modules.Identity.csproj
│
├── client/                                 # Angular SPA
│   ├── src/
│   │   ├── app/
│   │   │   ├── core/                       # Singleton services, guards, interceptors
│   │   │   ├── shared/                     # Reusable standalone components, pipes, directives
│   │   │   ├── features/                   # Feature-based route folders
│   │   │   │   ├── catalog/
│   │   │   │   │   ├── catalog.routes.ts
│   │   │   │   │   ├── catalog-list.component.ts
│   │   │   │   │   ├── catalog-list.component.html
│   │   │   │   │   ├── catalog-detail.component.ts
│   │   │   │   │   └── catalog-detail.component.html
│   │   │   │   └── auth/
│   │   │   │       ├── auth.routes.ts
│   │   │   │       ├── login.component.ts
│   │   │   │       └── login.component.html
│   │   │   ├── app.component.ts
│   │   │   ├── app.component.html
│   │   │   ├── app.config.ts
│   │   │   └── app.routes.ts
│   │   ├── styles.css                      # Global Tailwind imports only
│   │   └── index.html
│   ├── Dockerfile                           # Multi-stage: Node build → nginx
│   ├── nginx.conf                           # SPA serving + API reverse proxy
│   ├── tailwind.config.js
│   ├── angular.json
│   └── package.json
│
├── scripts/
│   └── verify-docker.sh                     # Deployment smoke test (not in the skeleton yet)
│
└── tests/
    ├── MyApp.Modules.Catalog.Tests/
    └── MyApp.Modules.Identity.Tests/
```

---

## Required (core to this stack — do not omit)

These ADRs define the fundamental architecture. Removing any of them breaks the coherence of the stack.

<!-- generated from profiles/profiles.toml — edit the manifest and run scripts/generate_profiles.py -->
| ADR | Summary | Depends On |
|-----|---------|-------------|
| `adrs/dotnet/modular-monolith.md` | Single deployable, feature modules as separate .csproj with clear boundaries | — |
| `adrs/dotnet/dbcontext-per-module.md` | Each module owns its own DbContext. Migrations are per-module. | `modular-monolith` |
| `adrs/dotnet/cross-module-by-id.md` | Modules reference each other by ID only. No cross-module navigation properties. | `modular-monolith`, `dbcontext-per-module` |
| `adrs/dotnet/thin-api-host.md` | API host is composition root only — no controllers, services, or business logic. | `modular-monolith` |
| `adrs/dotnet/service-layer-logic.md` | Controllers are thin. All business logic lives in service classes. | — |
| `adrs/dotnet/dto-at-boundary.md` | Never expose EF entities via API. Mapping happens in service layer. | `service-layer-logic` |
| `adrs/dotnet/async-all-the-way.md` | All I/O uses async/await. Async suffix on service methods. | — |
| `adrs/angular/standalone-components.md` | All components standalone. No NgModules. | — |
| `adrs/deployment/docker-multi-stage-builds.md` | All components packaged as Docker images with multi-stage builds. `dotnet/aspnet` final stage for backend. | — |
| `adrs/deployment/env-connection-urls.md` | All config via env vars. External services via connection URLs. Strongly-typed `IConfiguration` sections validate at startup. | — |
| `adrs/deployment/container-per-process.md` | API and frontend as separate containers. | `docker-multi-stage-builds` |
| `adrs/deployment/local-dev-compose.md` | `docker-compose.yml` for local infra, `docker-compose.prod.yml` for app services on shared network. | `docker-multi-stage-builds`, `env-connection-urls` |

## Recommended (strong defaults — can be swapped with noted alternatives)

These are battle-tested defaults. You can swap them, but you should have a good reason.

<!-- generated from profiles/profiles.toml — edit the manifest and run scripts/generate_profiles.py -->
| ADR | Summary | Alternative |
|-----|---------|-------------|
| `adrs/dotnet/rfc7807-errors.md` | RFC 7807 Problem Details for all errors. Global exception handler. | Custom error envelope (not recommended) |
| `adrs/dotnet/xunit-per-module-tests.md` | xUnit test projects mirroring modules/layers. Real PostgreSQL (Testcontainers) for data-access tests. | NUnit (viable alternative) |
| `adrs/dotnet/structured-logging.md` | ILogger<T> with message templates. JSON output + correlation IDs in production. | Serilog as host provider (compatible) |
| `adrs/deployment/github-actions-ci.md` | CI gate on every push/PR: lint (enforcement configs), typecheck, tests, build. Deploys are separate workflows. | GitLab CI / Azure DevOps (if repos move) |
| `adrs/database/uuid-primary-keys.md` | All PKs are UUIDs. No auto-increment. | Auto-increment integers (simpler but less secure) |
| `adrs/database/snake-case-naming.md` | snake_case tables/columns via EF Core naming convention. | PascalCase with quoting (non-idiomatic for PostgreSQL) |
| `adrs/database/timestamptz-always.md` | All datetimes are timestamptz. C# uses DateTimeOffset. | timestamp without timezone (loses timezone context) |
| `adrs/api/rest-envelope.md` | All responses wrapped in `{ data, meta }` envelope. | Flat responses with pagination in headers |
| `adrs/api/jwt-bearer-auth.md` | JWT Bearer tokens. Short-lived access + rotated refresh. | Session cookies (if not SPA architecture) |
| `adrs/angular/separate-template-file.md` | Component templates in separate `.html` files via `templateUrl`. No inline templates. | Inline `template` strings (loses HTML tooling and readability) |
| `adrs/angular/signals-state.md` | Angular Signals for reactive state. RxJS only for HTTP/async. | RxJS BehaviorSubjects (more boilerplate) |
| `adrs/angular/tailwind-no-css.md` | Tailwind utility classes only. No component CSS files. | Component-scoped SCSS (if team prefers) |
| `adrs/deployment/nginx-spa-proxy.md` | Nginx serves built SPA and reverse-proxies `/api/` to backend. `try_files` for client-side routing. | Serving SPA from backend framework or separate CDN |
| `adrs/deployment/queue-based-decoupling.md` | Cross-module async work via a durable queue behind `IQueueProvider` (SQS on AWS; RabbitMQ/Redis in compose deployments). | Direct synchronous calls between modules (tighter coupling, cascading failures) |
| `adrs/deployment/idempotent-queue-consumers.md` | At-least-once discipline: idempotent handlers keyed on event ID, DLQ on every queue, triage-fix-redrive. | None viable — an SQS pipeline without DLQs is an unmonitored outage |
| `adrs/deployment/correlation-propagation.md` | One correlation ID from ingress through every queue hop and log scope. | Managed tracing only (X-Ray/OTel — complementary, sampling-limited) |
| `adrs/database/transactional-outbox.md` | Correctness-critical events written in-transaction, drained by a scheduled dispatcher; latency-critical hints may bypass with a reconciliation path. | Direct enqueue everywhere (accepts lost events on crash) |
| `adrs/database/schema-per-module.md` | Each module owns a PG schema; ORM default-schema per module; optional per-module DB roles. | Single shared schema with review-enforced boundaries (Pattern B — drifts under team growth) |
| `adrs/dotnet/module-facade.md` | One public `I<Module>ModuleApi` facade per consumed module; snapshot records; everything else internal. | Per-purpose contract interfaces in the shared contracts project (multiplies per consumer) |
| `adrs/deployment/rabbitmq-broker.md` | RabbitMQ as the production broker behind the queue abstraction: direct exchanges for work queues, topic exchanges for domain-event fan-out, DLX-based retry and dead-letter topology declared in code. | Redis Streams (lighter when Redis is already present; retry/DLQ machinery moves into app code) |
| `adrs/database/connection-budget.md` | The database's connection limit is a written budget: an explicit pool size for each process, copies times pool summed below the limit; serverless functions only through a pooling proxy, with capped concurrency. | A pooler in front of the database (PgBouncer, a managed proxy), under the same written budget |
| `adrs/database/standby-and-tested-restore.md` | The production database has a standby in another failure domain with automatic failover, point-in-time backups, and a restore that was actually carried out. | Backups only, with the recovery time accepted in writing (not for systems people work in all day) |

## Optional (pick based on project needs)

These address specific concerns that not every project has.

<!-- generated from profiles/profiles.toml — edit the manifest and run scripts/generate_profiles.py -->
| ADR | Summary | When to Include |
|-----|---------|-------------|
| `adrs/database/soft-deletes.md` | Soft deletion via nullable `deleted_at` column. | Projects needing audit trails or undo capability |
| `adrs/api/offset-pagination.md` | Offset pagination with page/pageSize/sortBy/sortDir. Requires `rest-envelope`. | Any project with list endpoints |
| `adrs/api/role-based-authorization.md` | Role gates at the endpoint layer + ownership checks in services. Deny by default. Requires `jwt-bearer-auth`. | Policy engine (OPA/Casbin) at larger scale |
| `adrs/api/external-provider-bridge.md` | Third-party platform API isolated in one Bridge module; HMAC-validated webhooks normalized at the edge. | Systems that call a third-party platform's API or receive its webhooks |
| `adrs/api/realtime-push-sse.md` | Server-sent events from the API process for live updates (same origin, same auth, resumable by Last-Event-ID, in-process fan-out) and standard Web Push with hub-owned VAPID keys for clients that are not connected. Single-replica scope; more replicas mean a broker behind the same endpoints. | Dashboards people watch change, agents reporting in, anything that must reach a phone with the app closed |
| `adrs/database/shared-database-tenancy.md` | All tenants in one database: tenant id on every table, enforced by row-level security, set once for each unit of work from a validated source. | More than one customer organisation in one installation |

---

## Key Cross-Cutting Concerns

When using this stack, these patterns emerge from the combination of ADRs:

- **Naming translation:** C# PascalCase properties automatically map to snake_case database columns and camelCase JSON (via System.Text.Json default policy)
- **Time handling:** Backend stores UTC DateTimeOffset, database uses timestamptz, frontend converts to local display time
- **ID strategy:** UUIDs flow end-to-end: generated in C#, stored as uuid in PostgreSQL, serialized as strings in JSON
- **Auth flow:** Angular app stores JWT in memory or httpOnly cookie, sends via Authorization header, .NET validates with `[Authorize]`
- **Module isolation:** Each module is a .csproj with its own DbContext, controllers, services, and DTOs. Cross-module communication is by ID + shared interface only.
- **Environment parity via connection URLs:** The same application code connects to `localhost:5432` in development and `infra-postgres:5432` in production. The infrastructure topology is invisible to the application.
- **No secrets in images:** Environment variables are injected at runtime via `.env` files or orchestrator configuration. Docker images are environment-agnostic and promotable across stages.
- **Health check chain:** PostgreSQL reports health via `pg_isready`. The API reports health via `GET /health`. Docker Compose enforces startup order via `depends_on` with `condition: service_healthy`.

## Development Workflow

- **Local development first:** Set up local development immediately after the base projects have minimal setup (solution structure, project references, empty DbContexts, and module registration wired in `Program.cs`). The application must build, run, and be locally testable before adding any feature code. This ensures a fast feedback loop and catches configuration issues early — never defer local dev setup to "later".

### Local Development Commands

```bash
# Start backing services (PostgreSQL)
docker compose up -d

# Run migrations
dotnet ef database update --project src/MyApp.Modules.Catalog

# Start API with hot-reload
dotnet run --project src/MyApp.Api

# Start frontend dev server (separate terminal, proxies /api to localhost:5000)
cd client && ng serve --proxy-config proxy.conf.json
```

### Production Deployment

```bash
# Build images
docker compose -f docker-compose.prod.yml build

# Start application services (infra network must already exist)
docker compose -f docker-compose.prod.yml up -d

# Run migrations
# The runtime image has no SDK, so `dotnet ef` cannot run inside the API container.
# Build one EF migration bundle for each module's DbContext in the Dockerfile's SDK stage and run them
# as a one-shot compose service that the API waits for. (The skeleton does not have this yet.)

# Verify
# As the skeleton stands, nginx answers this with the SPA's index.html whether or not the API is up.
# Serve health under /api/ with a real database check before relying on it.
curl http://localhost:<port>/health
```
