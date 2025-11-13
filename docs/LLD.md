# Low-Level Design (LLD) — Hub Shared API

Last updated: 2025-11-13 08:52:14  
Author: Draft by assistant (ready for review and iteration)

## Purpose
This LLD describes the internal structure and design details for the Hub Shared API solution in this repository (api.hub.jobrock.com.sln). It provides module responsibilities, data models, API contracts, sequence flows, deployment and operational guidance to implement and maintain the system.

## Repository overview (top-level modules)
- api.hub.jobrock.com.sln — Visual Studio solution for the project.
- Hub.Web.Api — REST API project exposing endpoints to clients (mobile/web).
- Hub.Business — Business logic layer containing service orchestration, validators and domain logic.
- Hub.Business.Salesforce — Integration components for Salesforce (connectors, mappers).
- Hub.Business.Entities — Domain entities/DTOs used across layers.
- Hub.Data — Data access layer (repositories, EF/ORM models, migrations).
- Hub.Data.Logs — Logging persistence (structured logs, audit trails).
- Hub.BackgroundService — Long-running background processing (email, batch jobs).
- Hub.Analyzers — Static analyzers / data analyzers (optional analytics).
- AutomationActionFunction / BulkActionFunction — Serverless functions (Azure Functions) for automation/bulk processing.
- Hub.ARM — ARM templates and infra-as-code artifacts.
- Core.Common — Shared helpers, constants, utilities.
- Hub.Test — Unit/integration tests.
- DLL — 3rd-party or local assemblies (if any).
- Misc config files: .dockerignore, .editorconfig, .gitignore.

## Target Architecture (layered)
Client (Web/Mobile)
  -> API Layer (Hub.Web.Api, JWT/OAuth) 
    -> Business Layer (Hub.Business, domain services)
      -> Integration Layer (Hub.Business.Salesforce, external APIs)
      -> Data Layer (Hub.Data repositories, DB)
    -> Background & Functions (Hub.BackgroundService, Azure Functions)
Observability: Hub.Data.Logs, AppInsights/Prometheus, centralized logs

## Component responsibilities

- Hub.Web.Api
  - Expose REST endpoints.
  - Authentication & Authorization, request validation.
  - Map incoming DTOs to business DTOs, call Hub.Business services.
  - Return standard API responses and error codes.

- Hub.Business
  - Domain services (JobService, OrganizationService, UserService, ApplicationService).
  - Transaction boundaries and orchestration.
  - Input validation and business rules.
  - Raise domain events for background processing.

- Hub.Business.Salesforce
  - Salesforce connector (OAuth token management, retry policies).
  - Mappers transforming local entities to Salesforce schemas.
  - Queued/scheduled synchronization handlers.

- Hub.Data
  - Repository implementations (IRepository<T>, specific repositories).
  - Persistence models (EF Core or equivalent), migrations.
  - Unit-of-work or DbContext management.

- Hub.Data.Logs
  - Structured audit logging for important events and errors.
  - Log retention and rotation strategies.

- Hub.BackgroundService / Functions
  - Consume domain events, scheduled tasks, heavy/batch processing (imports/exports).
  - Azure Functions for self-contained actions (automation, bulk jobs).

- Core.Common
  - Cross-cutting concerns: DTO base classes, mapping helpers, custom exceptions, configuration models.

## Key design decisions
- Use layered architecture with clear dependency direction (Web -> Business -> Data).
- DTOs for external boundary; domain entities internal to business/data layers.
- Use dependency injection throughout.
- Use asynchronous patterns (async/await) for I/O bound operations.
- Use policies for retries (Polly) when calling external services (Salesforce).
- Use centralized error handling middleware in Hub.Web.Api to return consistent API error responses.
- Secure APIs with JWT Bearer tokens (or OAuth2) and role-based authorization.

## Data model (core entities - suggested)
Note: adapt types to actual DB and business specifics.

- User
  - Id: GUID
  - Email: string
  - FirstName: string
  - LastName: string
  - Roles: string[]
  - CreatedAt, UpdatedAt

- Organization
  - Id: GUID
  - Name: string
  - ContactEmail: string
  - Address: string
  - CreatedAt, UpdatedAt

- Job (Vacancy)
  - Id: GUID
  - OrganizationId: GUID
  - Title: string
  - Description: string (rich text)
  - Location: string
  - Type: enum (Volunteer, PartTime, FullTime)
  - Status: enum (Draft, Published, Expired)
  - CreatedByUserId: GUID
  - PublishedAt, ExpiresAt, CreatedAt, UpdatedAt

- Application (User applies to Job)
  - Id: GUID
  - JobId: GUID
  - UserId: GUID (nullable if external)
  - Message: string
  - Status: enum (New, Contacted, Rejected, Hired)
  - CreatedAt, UpdatedAt

- AuditLog (in Hub.Data.Logs)
  - Id, EventType, Source, Payload (JSON), CreatedAt, CorrelationId

## Example API contracts (REST)

- Authorization
  - POST /api/auth/login -> returns { accessToken, refreshToken, expiresIn }
  - POST /api/auth/refresh -> returns new access token

- Jobs
  - GET /api/jobs?page=1&pageSize=20 -> List<JobDto>
  - GET /api/jobs/{id} -> JobDto
  - POST /api/jobs -> 201 Created, Location header
  - PUT /api/jobs/{id} -> 200 OK
  - DELETE /api/jobs/{id} -> 204 No Content

- Applications
  - POST /api/jobs/{id}/apply -> 201 Created
  - GET /api/jobs/{id}/applications -> List/ApplicationDto>

Standardize responses:
- Success envelope:
  {
    "data": ...,
    "meta": { "requestId": "...", "timestamp": "..." }
  }
- Error envelope:
  {
    "error": {
      "code": "Validation.Error",
      "message": "...",
      "details": [ ... ],
      "requestId": "..."
    }
  }

## Sequence flows (example)
1) Create Job (client -> API -> Business -> Data)
- Client POST /api/jobs with JobCreateDto
- API validates DTO, maps to domain request
- JobService.CreateAsync performs business validation, repository.Add, SaveChanges
- JobService publishes "JobCreated" event
- API returns 201 with JobDto

2) Apply to Job + Notify Organization
- Client POST /api/jobs/{id}/apply
- API calls ApplicationService.CreateAsync
- ApplicationService persists Application, enqueues notification event
- BackgroundService picks notification event and sends email + logs

## Interfaces and sample signatures

- IRepository<T>
  - Task<T> GetAsync(Guid id);
  - Task<PagedResult<T>> QueryAsync(QuerySpec spec);
  - Task AddAsync(T entity);
  - void Update(T entity);
  - void Remove(T entity);

- IJobService
  - Task<JobDto> CreateAsync(JobCreateDto dto, Guid createdBy);
  - Task<JobDto> UpdateAsync(Guid id, JobUpdateDto dto);
  - Task PublishAsync(Guid id);

- ISalesforceClient
  - Task PushJobAsync(SalesforceJobModel model);
  - Task<AuthToken> RefreshTokenAsync();

## Error handling
- Global exception handling middleware in Hub.Web.Api.
- Map exceptions to HTTP codes:
  - ValidationException -> 400 Bad Request
  - UnauthorizedAccessException -> 401/403
  - EntityNotFoundException -> 404
  - BusinessRuleViolationException -> 422
  - Unhandled -> 500 (log stack trace, return safe message)
- Include a requestId in responses for traceability.

## Logging & Observability
- Use structured logging (Serilog) writing to console and Hub.Data.Logs / AppInsights.
- Add correlation ID middleware to propagate across services and logs.
- Emit metrics (request rates, latencies, error rates) to Prometheus or Application Insights.
- Instrument background jobs and function executions with telemetry.

## Security
- Use HTTPS everywhere.
- Use OAuth2/JWT for APIs. Validate scopes/roles.
- Secure secrets in Azure Key Vault (DB connection strings, Salesforce credentials).
- Implement input validation, output encoding, rate limiting, and sensitive data masking in logs.

## Persistence & Migrations
- Prefer EF Core migrations (or chosen ORM migrations) under Hub.Data/Migrations.
- Connection pooling and sensible timeouts.
- Use read-replica pattern for read-heavy endpoints if needed.
- Ensure data retention policies for Hub.Data.Logs.

## Integration with Salesforce
- Use a connector in Hub.Business.Salesforce with:
  - Token storage/refresh (cached and secure)
  - Circuit breaker and retry policies
  - Idempotency handling for retrying push operations
  - Mapping layer translating local models to Salesforce objects

## Background processing
- Use either:
  - HostedService (IHostedService) in Hub.BackgroundService for scheduled tasks and background queues
  - Azure Functions (AutomationActionFunction/BulkActionFunction) for event-driven or serverless workloads
- Use durable queues (Azure Service Bus / Storage Queues) for event decoupling.

## Testing
- Unit tests in Hub.Test for business logic and mappers.
- Integration tests for API endpoints using in-memory DB or test database.
- Contract tests for external integrations (use recorded stubs for Salesforce).
- E2E tests for UI flows.

## Deployment
- Containerize Hub.Web.Api (Dockerfile exists or create one).
- ARM templates in Hub.ARM for infra provisioning.
- CI pipeline (GitHub Actions) to:
  - Build solution, run tests, run static analyzers
  - Publish artifacts and build Docker image
  - Deploy to staging via ARM template & image
- CD pipeline to promote to production with approval gates.

## Non-functional requirements (suggestions)
- Latency: 95th percentile < 300ms for read endpoints
- Throughput: scale-out using Kubernetes / App Service Plan
- Availability: SLA >= 99.9%
- RPO/RTO for DB: per business requirement (daily/sync)

## Suggested repository artifacts to add
- docs/LLD.md (this file)
- diagrams/architecture.puml and diagrams/sequence-create-job.puml (PlantUML files)
- docs/ADR-001-auth.md (architecture decision records)
- CI workflow: .github/workflows/ci.yml
- docs/README-architecture.md

## Next steps (recommended)
1. Review and confirm domain entities and their fields by inspecting Hub.Business.Entities and Hub.Data models in the repo.
2. Produce PlantUML diagrams (component and sequences) — already added under docs/diagrams.
3. Generate DTO and interface stubs based on confirmed entities and add them to the repo.
4. Produce an ADR for authentication and external integration decisions.
5. Create/update CI workflow to run tests and linting.
