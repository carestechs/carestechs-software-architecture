---
category: deployment
stack: dotnet
status: Active
requires: []
conflicts_with:
  - adrs/deployment/docker-multi-stage-builds.md
  - adrs/deployment/container-per-process.md
  - adrs/deployment/local-dev-compose.md
last_reviewed: 2026-12-01
verify_against:
  - Amazon.Lambda.AspNetCoreServer.Hosting
  - AWS price list (Lambda, API Gateway, CloudWatch Logs, VPC)
---

# AWS Lambda Serverless Deployment

## Decision

Each module's API is deployed as an AWS Lambda function on arm64 behind an API Gateway HTTP API, using `Amazon.Lambda.AspNetCoreServer.Hosting`. The full ASP.NET Core application runs inside Lambda with proxy integration. In development, the application runs as a standard Kestrel server. The Lambda hosting is conditionally added only in production via environment detection. A function is attached to a VPC only when it must reach something that lives in one, and every function's log group is declared with a retention.

## Rationale

- Lambda eliminates server management, has no idle cost (compute is provisioned per invocation), and scales automatically under load. For APIs with variable traffic patterns, this reduces costs compared to always-on EC2 or ECS instances.
- Alternatives considered: ECS Fargate (viable for consistent-traffic APIs but requires capacity planning and costs more at low traffic), EC2 with ASP.NET (rejected — operational overhead of patching, scaling, load balancing), Azure Functions (rejected — AWS ecosystem is the target platform).
- `Amazon.Lambda.AspNetCoreServer.Hosting` allows the same `Program.cs` to run both locally as Kestrel and in Lambda. No code changes needed between environments — only `AddAWSLambdaHosting(LambdaEventSource.HttpApi)` is conditionally registered.
- Each module deploys as its own Lambda function with its own API Gateway, enabling independent scaling and deployment pipelines.
- The declared conflicts with the Docker ADRs concern application packaging: APIs deploy as zip-based Lambda functions and are never containerized. Running local infrastructure in a container during development (e.g., a PostgreSQL container), or Docker images for AWS Batch workers (`aws-batch-workers.md`), does not contradict this.
- "No idle cost" is true of the function and false of what is put around it by habit. Four defaults decide the bill of a system of this kind (price list, São Paulo, December 2026; production evidence, audit of 2026-11-29: in a system serving tens of requests a second, the logs and the API gateway together cost more than all function compute):
  - **HTTP API, not REST API.** $1.59 against $4.25 a million requests. A REST API is taken only for something it alone has (API keys with usage plans, request validation, response caching, private endpoints, AWS WAF), and the template says which.
  - **arm64, not x86_64.** $0.0000133 against $0.0000167 a GB-second, for the same .NET code.
  - **Logs with an end.** A log group Lambda creates by itself is kept for ever: $0.90 a GB taken in, then $0.04 a GB every month after. A declared log group has a retention, and what is written at `Information` in production is chosen, not everything.
  - **A VPC only where something lives in one.** A function in a VPC reaches neither the internet nor most AWS services without a NAT gateway ($0.093 an hour, about $68 a month, and $0.093 a GB) or an interface endpoint for each service ($0.021 an hour in each zone). Functions, HTTP APIs, queues and on-demand tables need no VPC; a relational database does.

## Constraints (non-negotiable for AI)

- Each module's API MUST be deployed as its own Lambda function. NEVER combine multiple modules into a single Lambda.
- The API in front of a function MUST be an API Gateway HTTP API (`AWS::Serverless::HttpApi`, payload format 2.0), with `AddAWSLambdaHosting(LambdaEventSource.HttpApi)`. A REST API is allowed only for a feature the HTTP API lacks, named in a comment on the resource — and then the hosting source is `LambdaEventSource.RestApi`.
- `AddAWSLambdaHosting(...)` MUST be registered only in the production code path, NEVER in development or testing.
- Development MUST use standard Kestrel hosting (`dotnet run`) with no Lambda dependencies active.
- The Lambda handler MUST be the assembly name (e.g., `SiteManagement.Api`), configured as the `Handler` property in CloudFormation.
- Every function MUST declare `Architectures: [arm64]`. x86_64 is allowed only for a native dependency with no arm64 build, named in a comment on the function.
- A function MUST be attached to a VPC only when it reaches something inside one (the relational database or its proxy), in private subnets, with access by security group. A function that needs neither MUST NOT be attached. Every always-on part the network then needs (a NAT gateway, an interface endpoint) MUST be listed in the template's description with its monthly price — NEVER added as a default.
- Every function's log group MUST be declared in the template with `RetentionInDays` set (30 unless the project states another number). NEVER let Lambda create the log group, and NEVER run production at `Debug` level.
- Environment variables (`ASPNETCORE_ENVIRONMENT: Production`) MUST be set on the Lambda function to activate production configuration.
- Lambda memory and timeout MUST be explicitly configured in the infrastructure template. Default: 512 MB memory, 30 seconds timeout for API functions (the gateway waits no longer than 30 seconds).
- A request that is held open while it waits (long polling) is billed for the whole wait and holds one concurrent execution. An endpoint that waits MUST have its cost at the expected number of waiting callers written beside it, or be served by something billed by the message.
