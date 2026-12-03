---
category: deployment
stack: dotnet
status: Active
requires: []
conflicts_with: []
last_reviewed: 2026-12-01
---

# Maintenance CLI and Scheduler Workers

## Decision

Recurring maintenance tasks (data migration, pipeline verification, metric recomputation) are implemented as named routines with two ways in: a CLI for on-demand execution (`run <routine> [--dry-run]`) and a schedule for periodic automated execution. Routines are registered in DI and selected by name at runtime. What keeps the schedule depends on the deployment: where processes run all the time, a `BackgroundService` on a timer inside the worker; on AWS Lambda, one schedule for each routine in the infrastructure template, which invokes the worker function with the routine's name.

## Rationale

- Operations teams need to run maintenance routines ad-hoc (investigate, backfill, verify) without deploying or scheduling — a CLI mode with `list` and `run <name>` commands enables this with familiar tooling
- Recurring tasks (nightly imports, hourly validations) need a schedule that runs the same routines without a person
- A `--dry-run` flag on every routine lets operators preview side effects before committing, which is critical for data migration and cleanup tasks that touch production state
- Registering routines by name in DI keeps the worker extensible — new routines are added by implementing an interface and registering in `Program.cs`, with no changes to the CLI framework
- A Lambda function has no process that stays up to hold a timer, and one kept warm to hold it would be billed for waiting. A schedule in the template (EventBridge Scheduler) costs nothing while it waits, shows every routine's interval in one reviewed file, and invokes the same routine classes the CLI runs.

## Constraints (non-negotiable for AI)

- The routines MUST be reachable in two ways: (1) CLI — `list` prints all registered routine names; `run <routine-name>` executes a single routine by name and exits. (2) Schedule — in a deployment with long-running processes, the worker started with no arguments runs a `BackgroundService` that executes the configured routines on a timer; on AWS Lambda, a worker function invoked directly with `{ RoutineName, DryRun }` by one schedule for each routine, declared in the infrastructure template. NEVER a timer or a wait inside a Lambda function.
- Every routine MUST support a `--dry-run` flag that logs what would happen without modifying any state — this applies to the CLI and to the schedule
- Routines MUST be registered in DI as implementations of a common interface (e.g., `IMaintenanceRoutine` with `Name`, `ExecuteAsync(options)`) and resolved by name at runtime — NEVER use `if/switch` on routine name strings in `Program.cs`
- The CLI `run` command MUST accept optional flags (e.g., `--no-aws` for offline testing) and pass them to the routine via an options object — NEVER use environment variables for per-invocation flags
- Routines that write to external systems (databases, APIs, queues) MUST log the action and target before executing, so the operator can verify correctness from the output
- Intervals and the list of enabled routines MUST NOT be in code. The `BackgroundService` reads them from configuration (the parameters provider of `adrs/deployment/aws-secrets-parameters.md` in AWS deployments, or the stack's configuration ADR otherwise); on Lambda they are the schedules of the template, each with a comment saying what the routine does.
- A routine run by a schedule MUST be safe to run twice and to be cut short: a schedule can fire again before the last run ended, and a Lambda invocation ends at its timeout.
