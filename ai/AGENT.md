# AGENT.md — AI Coding Assistant Guidelines

> Shared rules for AI coding assistants (GitHub Copilot, ChatGPT, Claude, Cursor, etc.)
> working on the **DistributedSystem** project.

---

## 1. Project Overview

**DistributedSystem** is a CQRS-based distributed system built with .NET 7 that demonstrates
event-driven architecture using RabbitMQ as the message broker.

| Concern | Technology |
|---------|------------|
| Command API | ASP.NET 7, Carter, MediatR, EF Core, SQL Server |
| Query API | ASP.NET 7, Carter, MediatR, MongoDB |
| Messaging | RabbitMQ via MassTransit |
| Caching | Redis (StackExchange.Redis) |
| API Gateway | YARP Reverse Proxy |
| Auth | JWT Bearer tokens |
| Background Jobs | Quartz.NET (Outbox pattern) |
| Serialization | Newtonsoft.Json |
| Validation | FluentValidation |
| Mapping | AutoMapper |
| Logging | Serilog (Console + Rolling File) |
| Containers | Docker Compose (infrastructure only) |

### Solution Structure

```
DistributedSystem/
├── src/
│   ├── DistributedSystem.API            # Command host (entry point)
│   ├── DistributedSystem.Application    # Command handlers, behaviors, mapping
│   ├── DistributedSystem.Domain         # Entities, aggregates, value objects
│   ├── DistributedSystem.Contract       # Shared DTOs, commands, queries, events
│   ├── DistributedSystem.Infrastructure # MassTransit, Redis, JWT, Quartz jobs
│   ├── DistributedSystem.Persistence    # EF Core, repositories, migrations, outbox
│   ├── DistributedSystem.Presentation   # Carter endpoint modules
│   ├── Query/
│   │   ├── Query.API                    # Query host (entry point)
│   │   ├── Query.Application            # Query handlers, projections
│   │   ├── Query.Domain                 # Mongo documents, repository abstractions
│   │   ├── Query.Infrastructure         # MassTransit consumers, observers
│   │   ├── Query.Persistence            # Mongo repository implementations
│   │   └── Query.Presentation           # Carter endpoint modules
│   ├── ReverseProxy/
│   │   └── ApiGateway                   # YARP gateway with JWT
│   └── Authorization/
│       └── AuthorizationApi             # Auth service
├── docker-compose.Dev.Infrastructure.yaml
└── DistributedSystem.sln
```

### Architecture Flow

```
Client → ApiGateway (YARP) → Command API ──writes──→ SQL Server
                                  │
                                  ├─ Outbox table (via EF interceptor)
                                  └─ Quartz Job publishes outbox → RabbitMQ
                                                                      │
                            Query API ← MassTransit Consumer ←────────┘
                                │
                                └─ Projects into MongoDB
```

---

## 2. Coding Standards

### Naming Conventions

| Element | Convention | Example |
|---------|-----------|---------|
| Namespace | PascalCase, match folder path | `DistributedSystem.Domain.Entities` |
| Class / Record | PascalCase | `ProductCreated`, `OutboxMessage` |
| Interface | `I` prefix + PascalCase | `IRepositoryBase<T, TId>` |
| Method | PascalCase | `GetByIdAsync()` |
| Property | PascalCase | `CreatedOnUtc` |
| Private field | `_camelCase` | `_unitOfWork` |
| Parameter / Local | camelCase | `cancellationToken` |
| Constant | PascalCase | `DefaultPageSize` |
| Generic type | `T` prefix | `TEntity`, `TId` |

### Clean Code Principles

- Keep methods short and focused — one responsibility per method.
- Prefer explicit types for public APIs; use `var` for local variables when the type is obvious.
- Avoid magic numbers and strings — use constants or configuration.
- Favor immutability: use `record` types for DTOs, commands, queries, and events.
- Return `Result<T>` objects instead of throwing exceptions for expected failures.
- Do not suppress warnings without a documented reason.

### SOLID Principles

- **S** — Each class has a single reason to change. Handlers handle one command/query.
- **O** — Extend behavior through MediatR pipeline behaviors, not by modifying existing handlers.
- **L** — Repository abstractions in Domain must be honored by Persistence implementations.
- **I** — Prefer small, focused interfaces (`IRepositoryBase`, `IUnitOfWork`) over fat ones.
- **D** — All layers depend on abstractions defined in Domain or Contract, never on concrete implementations.

### Folder Conventions

- **Domain layer**: `Entities/`, `Aggregates/`, `ValueObjects/`, `Abstractions/`, `Exceptions/`.
- **Application layer**: `UseCases/{Feature}/Commands/`, `UseCases/{Feature}/Queries/`, `Behaviors/`.
- **Infrastructure layer**: `DependencyInjection/Extensions/`, `Consumer/`, `BackgroundJobs/`.
- **Persistence layer**: `Repositories/`, `Configurations/`, `Migrations/`, `Interceptors/`.
- **Presentation layer**: `APIs/` (Carter modules grouped by feature).
- **Contract**: `Services/{Feature}/`, `Extensions/`, `Abstractions/`.

---

## 3. Backend Guidelines (.NET)

### Layered Architecture

```
Presentation → Application → Domain
      ↓              ↓
Infrastructure   Persistence
      ↓              ↓
  (RabbitMQ)    (SQL / Mongo)
```

- **Domain** has zero external dependencies (except Contract).
- **Application** references Domain and Contract — never Infrastructure or Persistence directly.
- **Infrastructure** and **Persistence** implement abstractions defined in Domain.
- **Presentation** only depends on Contract (sends commands/queries via `ISender`).

### Controller / Endpoint Pattern

This project uses **Carter** minimal endpoint modules, not traditional MVC controllers.

```csharp
public class ProductApi : ICarterModule
{
    public void AddRoutes(IEndpointRouteBuilder app)
    {
        var group = app.NewVersionedApi("Products")
            .MapGroup("api/v{version:apiVersion}/products");

        group.MapPost("", CreateProduct);
    }

    private static async Task<IResult> CreateProduct(
        ISender sender,
        [FromBody] Command.CreateProductCommand request)
    {
        var result = await sender.Send(request);
        return result.IsFailure
            ? HandlerFailure(result)
            : Results.Ok(result);
    }
}
```

**Rules:**
- Keep endpoints thin — delegate all logic to MediatR handlers.
- Use `ISender.Send()` to dispatch commands and queries.
- Map failure results through `ApiEndpoint.HandlerFailure` for consistent ProblemDetails.
- Group endpoints by feature and apply API versioning.

### Dependency Injection

- Register services in `ServiceCollectionExtensions` classes within each layer's `DependencyInjection/Extensions/` folder.
- Use `IServiceCollection` extension methods — one per layer (`AddInfrastructure`, `AddPersistence`, etc.).
- Prefer `AddScoped` for repositories and unit-of-work.
- Prefer `AddSingleton` for stateless services (e.g., serializer settings).
- Prefer `AddTransient` for MediatR behaviors and validators.
- Never resolve services manually with `IServiceProvider` inside business logic.

### Exception Handling

- Use the centralized `ExceptionHandlingMiddleware` — do not add try/catch in endpoints.
- For expected failures (validation, not-found), return a `Result.Failure(error)` — do not throw.
- Reserve exceptions for truly unexpected scenarios (infrastructure faults, null refs).
- Log exceptions at `Error` or `Fatal` level with structured context.

### Logging Strategy

- **Serilog** is the sole logging provider; do not use `Console.WriteLine` or `Debug.WriteLine`.
- Use structured logging: `Log.Information("Processing order {OrderId}", orderId)`.
- Request/response logging is handled by MediatR pipeline behaviors (`TracingPipelineBehavior`, `PerformancePipelineBehavior`).
- MassTransit observers (`SendMessageObserver`, `ConsumeMessageObserver`, etc.) log all message activity.

---

## 4. Database & Performance

### SQL Server (Command Side)

- Use **EF Core** with code-first migrations.
- Configure entities via `IEntityTypeConfiguration<T>` — never use data annotations on entities.
- Use `IAuditableEntity` for automatic `CreatedOnUtc` / `ModifiedOnUtc` stamps.
- Avoid lazy loading in production paths; use explicit `.Include()` or projections.
- Keep migration files committed and sequential — never delete or reorder.

### MongoDB (Query Side)

- Annotate documents with `[BsonCollection("collection_name")]`.
- Use `IMongoRepository<T>` abstraction — do not access `IMongoCollection<T>` directly in handlers.
- Design projections as read-optimized flat documents.
- Index fields that are used in filters and sorts.

### Query Optimization

- Avoid N+1 queries — use joins or batch loading in EF Core.
- Use `AsNoTracking()` for read-only queries on the command side.
- Paginate all list endpoints — never return unbounded result sets.
- Profile slow queries with Serilog + EF Core logging in development.

### Outbox Pattern

- Domain events are captured by `ConvertDomainEventsToOutboxMessagesInterceptor` and written to the `OutboxMessage` table within the same transaction as the aggregate change.
- `ProcessOutboxMessagesJob` (Quartz) polls unprocessed rows and publishes them via MassTransit.
- Never publish domain events directly from handlers — always go through the outbox.

---

## 5. API Design

### RESTful Conventions

| Action | HTTP Method | Route Pattern | Status Code |
|--------|------------|---------------|-------------|
| Create | POST | `/api/v{ver}/resources` | 200 / 201 |
| Read one | GET | `/api/v{ver}/resources/{id}` | 200 / 404 |
| Read list | GET | `/api/v{ver}/resources` | 200 |
| Update | PUT | `/api/v{ver}/resources/{id}` | 200 / 404 |
| Delete | DELETE | `/api/v{ver}/resources/{id}` | 200 / 404 |

### Request / Response Format

- Commands and queries are defined as `record` types in the **Contract** project.
- All responses wrap results in a `Result<T>` envelope with `IsSuccess`, `IsFailure`, `Error`.
- Validation errors return a `ValidationResult` with an `Error[]` array.
- Use ProblemDetails (RFC 7807) for error responses via `HandlerFailure`.

### Error Handling Standard

```json
{
  "type": "https://tools.ietf.org/html/rfc7807",
  "title": "Validation Error",
  "status": 400,
  "detail": "One or more validation errors occurred.",
  "errors": [
    { "code": "Name.Required", "message": "Product name is required." }
  ]
}
```

- `400` — Validation failure (FluentValidation).
- `401` — Missing or invalid JWT.
- `404` — Resource not found (returned as `Result.Failure`).
- `500` — Unhandled exception (caught by `ExceptionHandlingMiddleware`).

---

## 6. DevOps & Deployment

### Docker Usage

- **Infrastructure only** is containerized locally via `docker-compose.Dev.Infrastructure.yaml`.
- RabbitMQ: `rabbitmq:3-management-alpine`, ports `5672` (AMQP) and `15672` (management UI).
- Redis: `redis:latest`, port `6379` (started manually via `docker run`).
- Application hosts run natively during development (`dotnet run`).

### Environment Configuration

- Base settings in `appsettings.json`; environment overrides in `appsettings.Development.json`.
- Sensitive values (connection strings, JWT secrets) stay in `appsettings.Development.json` — **never commit production secrets**.
- Configuration sections: `ConnectionStrings`, `JwtOption`, `MasstransitConfiguration`, `MessageBusOptions`, `MongoDbSettings`, `RedisConfiguration`.
- Bind options with `IOptions<T>` / `IOptionsMonitor<T>` — avoid reading `IConfiguration` directly in services.

### CI/CD Notes

- Ensure all projects build before pushing: `dotnet build DistributedSystem.sln`.
- Run EF migrations on the command database before deploying new versions.
- RabbitMQ topology (exchanges, queues) is auto-created by MassTransit — no manual setup required.

---

## 7. Testing

### Unit Test Conventions

> **Note:** No test projects exist yet. When adding tests, follow these conventions.

- Create test projects matching the layer: `DistributedSystem.Application.Tests`, `Query.Application.Tests`.
- Use **xUnit** as the test framework.
- Use **Moq** or **NSubstitute** for mocking abstractions.
- Use **FluentAssertions** for readable assertions.
- Name tests: `MethodName_Should_ExpectedBehavior_When_Condition`.
- Test MediatR handlers in isolation by mocking `IRepositoryBase` and `IUnitOfWork`.

### Integration Testing Approach

- Use **Testcontainers** for SQL Server, MongoDB, and RabbitMQ in integration tests.
- Use `WebApplicationFactory<Program>` to spin up the API host in-memory.
- Verify the full flow: endpoint → handler → database → outbox → consumer → projection.

---

## 8. AI Agent Rules

> These rules are **mandatory** for any AI assistant generating code in this project.

### Always Follow Existing Patterns

- Study the existing codebase before generating code. Match the established architecture (CQRS, MediatR, Carter, outbox).
- Use `record` types for commands, queries, and events in Contract.
- Place new features in the correct layer and folder — do not create new top-level projects without discussion.
- Follow the existing DI registration pattern (`ServiceCollectionExtensions`).

### Do Not Introduce New Libraries

- Do not add NuGet packages unless explicitly requested or clearly necessary.
- If a new package seems beneficial, **explain why** and wait for approval before adding.
- Prefer using what is already in the project (MediatR, MassTransit, FluentValidation, AutoMapper, Carter).

### Prefer Simple, Maintainable Solutions

- Choose readability over cleverness.
- Avoid premature optimization — keep it simple until profiling proves otherwise.
- Do not over-abstract. One level of abstraction is usually enough.
- Favor composition over inheritance.

### Explain Before Generating Complex Code

- Before writing infrastructure-level code (new MassTransit consumers, Quartz jobs, EF interceptors), explain the approach first.
- Provide a brief rationale for architectural decisions.
- If multiple approaches exist, present the trade-offs and recommend one.

### Ask for Clarification

- If requirements are ambiguous, ask before writing code.
- If the requested change conflicts with the existing architecture, raise the concern.
- If a change affects multiple layers (e.g., new domain event → outbox → consumer → projection), outline all the files that need modification.

### Code Generation Checklist

Before submitting generated code, verify:

- [ ] Follows the existing folder and namespace conventions.
- [ ] Commands/queries are defined in Contract, handlers in Application.
- [ ] New endpoints use Carter `ICarterModule`, not MVC controllers.
- [ ] FluentValidation validators exist for new commands.
- [ ] Domain events go through the outbox — not published directly.
- [ ] No `Console.WriteLine` — use Serilog.
- [ ] No hardcoded connection strings or secrets.
- [ ] `async/await` is used correctly with `CancellationToken` propagation.

---

## 9. Communication Style

- **Be concise.** Get to the point — avoid unnecessary filler.
- **Be precise.** Use correct .NET and domain terminology.
- **Show, don't tell.** Provide code examples rather than long explanations when possible.
- **Structure responses.** Use headings, bullet points, and code blocks for readability.
- **State assumptions.** If you make an assumption about the requirement, say so explicitly.
- **Flag risks.** If a change could break existing functionality or affect other services, call it out.
- **Respect the architecture.** Always frame suggestions within the existing CQRS / event-driven context.
