# Flow: CreateProductsV1

> Tài liệu dành cho người mới vào dự án.
> Mô tả chi tiết request `POST /api/v1/products` đi qua từng lớp cho đến khi trả về response,
> và sau đó event được đồng bộ sang Query Service (MongoDB) như thế nào.

---

## Tổng quan toàn bộ hệ thống

```mermaid
flowchart LR
    %% Client
    Client["👤 Client<br>(POST /api/v1/products)"]

    %% ========== WRITE SIDE ==========
    subgraph WriteSide ["✍️ Write Side — Command API"]
        direction TB

        Middleware["🛡️ ExceptionHandlingMiddleware<br>Bắt mọi exception → JSON error"]
        Endpoint["🌐 Carter Endpoint<br>ProductApi.CreateProductsV1"]

        subgraph Pipeline ["⚙️ MediatR Pipeline"]
            direction TB
            Validation["✅ ValidationPipelineBehavior<br>(FluentValidation — hiện skip)"]
            Performance["⏱️ PerformancePipelineBehavior<br>(Log warning nếu > 5s)"]
            Transaction["🔒 TransactionPipelineBehavior<br>(Begin TX → SaveChanges → Commit)"]
        end

        Handler["📦 CreateProductCommandHandler<br>Product.CreateProduct() + repo.Add()"]

        subgraph EFCore ["💾 EF Core SaveChangesAsync"]
            direction TB
            OutboxInterceptor["📤 OutboxInterceptor<br>DomainEvent → OutboxMessage row"]
            AuditInterceptor["📅 AuditableInterceptor<br>Set CreatedOnUtc"]
        end

        SQLServer[("🗄️ SQL Server<br>Products table<br>OutboxMessages table")]
    end

    %% ========== ASYNC BOUNDARY ==========
    subgraph AsyncZone ["⏳ Async — Eventual Consistency"]
        direction TB
        QuartzJob["⏰ Quartz Job<br>ProcessOutboxMessagesJob<br>(Poll mỗi ~100μs)"]
        MassTransit["🚌 MassTransit<br>IPublishEndpoint.Publish()"]
        RabbitMQ[("🐇 RabbitMQ<br>Exchange: product-created")]
    end

    %% ========== READ SIDE ==========
    subgraph ReadSide ["📖 Read Side — Query API"]
        direction TB
        Consumer["📥 ProductCreatedConsumer<br>Kiểm tra idempotency"]
        ProjectionHandler["📊 ProjectProductDetails...<br>EventHandler"]
        MongoDB[("🍃 MongoDB<br>Products collection<br>Events collection")]
    end

    %% ========== CONNECTIONS ==========
    Client -->|"HTTP POST<br>{name, price, description}"| Middleware
    Middleware --> Endpoint
    Endpoint -->|"ISender.Send()"| Validation
    Validation --> Performance
    Performance --> Transaction
    Transaction -->|"next()"| Handler
    Handler -->|"Domain Entity<br>+ RaiseDomainEvent"| EFCore
    Transaction -->|"SaveChangesAsync()"| EFCore
    OutboxInterceptor -.->|"INSERT cùng TX"| SQLServer
    AuditInterceptor -.->|"Set timestamps"| SQLServer
    Transaction -->|"CommitAsync()"| SQLServer

    Endpoint -->|"HTTP 200 OK<br>Result.Success()"| Client

    SQLServer -.->|"Outbox rows<br>(ProcessedOnUtc = null)"| QuartzJob
    QuartzJob -->|"Deserialize + Publish"| MassTransit
    MassTransit -->|"Publish message"| RabbitMQ

    RabbitMQ -->|"Deliver message"| Consumer
    Consumer -->|"ISender.Send(event)"| ProjectionHandler
    ProjectionHandler -->|"InsertOneAsync()"| MongoDB

    %% Styling
    style WriteSide fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
    style AsyncZone fill:#fff3e0,stroke:#ef6c00,stroke-width:2px
    style ReadSide fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
    style Pipeline fill:#f3e5f5,stroke:#7b1fa2,stroke-width:1px
    style EFCore fill:#fce4ec,stroke:#c62828,stroke-width:1px
    style SQLServer fill:#fff9c4,stroke:#f9a825
    style RabbitMQ fill:#ffccbc,stroke:#d84315
    style MongoDB fill:#c8e6c9,stroke:#2e7d32
```

---

## Flow chi tiết: Synchronous (trong cùng HTTP request)

```mermaid
flowchart TB
    %% Step 1
    Start(("🚀 Client gửi<br>POST /api/v1/products"))

    %% Step 2
    MW["🛡️ <b>Bước 1: ExceptionHandlingMiddleware</b><br>try { next() } catch { JSON error }<br><br><i>File: DistributedSystem.API/Middleware/ExceptionHandlingMiddleware.cs</i>"]

    %% Step 3
    EP["🌐 <b>Bước 2: Carter Endpoint</b><br>ProductApi.CreateProductsV1<br>Deserialize JSON → CreateProductCommand<br>Gọi ISender.Send(command)<br><br><i>File: DistributedSystem.Presentation/APIs/Products/ProductApi.cs</i>"]

    %% Step 4a
    VAL["✅ <b>Bước 3a: ValidationPipelineBehavior</b><br>Kiểm tra FluentValidation validators<br>⚠️ Hiện chưa có validator cho CreateProduct → SKIP<br><br><i>File: DistributedSystem.Application/Behaviors/ValidationPipelineBehavior.cs</i>"]

    %% Step 4b
    PERF["⏱️ <b>Bước 3b: PerformancePipelineBehavior</b><br>Start timer → gọi next() → Stop timer<br>Log warning nếu elapsed > 5000ms<br><br><i>File: DistributedSystem.Application/Behaviors/PerformancePipelineBehavior.cs</i>"]

    %% Step 4c
    TX["🔒 <b>Bước 3c: TransactionPipelineBehavior</b><br>1. Kiểm tra IsCommand() → true<br>2. CreateExecutionStrategy() (SQL retry)<br>3. BeginTransactionAsync()<br><br><i>File: DistributedSystem.Application/Behaviors/TransactionPipelineBehavior.cs</i>"]

    %% Step 5
    HANDLER["📦 <b>Bước 4: CreateProductCommandHandler</b><br>var product = Product.CreateProduct(NewGuid, name, price, desc)<br>_productRepository.Add(product) → DbContext.Add()<br>return Result.Success()<br><br><i>File: DistributedSystem.Application/UserCases/V1/Commands/Product/CreateProductCommandHandler.cs</i>"]

    %% Step 6
    DOMAIN["🏛️ <b>Bước 5: Domain Entity — Product.CreateProduct()</b><br>Validate: name.Length > 50 → throw ProductFieldException<br>new Product(id, name, price, description)<br>RaiseDomainEvent(new ProductCreated(...))<br>→ Event nằm trong memory của entity<br><br><i>File: DistributedSystem.Domain/Entities/Product.cs</i>"]

    %% Step 7
    SAVE["💾 <b>Bước 6: TransactionBehavior gọi SaveChangesAsync()</b><br>EF Core chạy 2 interceptors TRƯỚC KHI ghi DB"]

    %% Step 7a
    OUTBOX["📤 <b>Bước 6a: OutboxInterceptor</b><br>Scan ChangeTracker → tìm AggregateRoot<br>Lấy DomainEvents → ClearDomainEvents()<br>Serialize → tạo OutboxMessage row<br>AddRange vào cùng SaveChanges<br><br><i>File: DistributedSystem.Persistence/Interceptors/<br>ConvertDomainEventsToOutboxMessagesInterceptor.cs</i>"]

    %% Step 7b
    AUDIT["📅 <b>Bước 6b: AuditableInterceptor</b><br>EntityState.Added → CreatedOnUtc = UtcNow<br>EntityState.Modified → ModifiedOnUtc = UtcNow<br><br><i>File: DistributedSystem.Persistence/Interceptors/<br>UpdateAuditableEntitiesInterceptor.cs</i>"]

    %% Step 8
    SQL[("🗄️ <b>SQL Server</b><br>INSERT Products (Id, Name, Price, Desc, CreatedOnUtc)<br>INSERT OutboxMessages (Id, Type, Content, OccurredOnUtc)")]

    %% Step 9
    COMMIT["✅ <b>Bước 7: transaction.CommitAsync()</b><br>Cả 2 INSERT được commit NGUYÊN TỬ"]

    %% Step 10
    RESP["📨 <b>Bước 8: Response trả về Client</b><br>Result.Success() → Results.Ok(result)<br><br>HTTP 200 OK<br>{ isSuccess: true, isFailure: false, error: { code: '', message: '' } }"]

    End(("✅ Client nhận response"))

    %% Connections
    Start --> MW
    MW --> EP
    EP -->|"ISender.Send(cmd)"| VAL
    VAL -->|"next()"| PERF
    PERF -->|"next()"| TX
    TX -->|"next() — trong transaction"| HANDLER
    HANDLER -->|"Product.CreateProduct()"| DOMAIN
    DOMAIN -->|"return product (có event trong memory)"| HANDLER
    HANDLER -->|"return Result.Success()"| SAVE
    SAVE --> OUTBOX
    SAVE --> AUDIT
    OUTBOX --> SQL
    AUDIT --> SQL
    SQL --> COMMIT
    COMMIT -->|"return response ngược pipeline"| RESP
    RESP --> End

    %% Styling
    style Start fill:#a5d6a7,stroke:#2e7d32
    style End fill:#a5d6a7,stroke:#2e7d32
    style MW fill:#ffcdd2,stroke:#c62828
    style EP fill:#bbdefb,stroke:#1565c0
    style VAL fill:#e1bee7,stroke:#7b1fa2
    style PERF fill:#e1bee7,stroke:#7b1fa2
    style TX fill:#e1bee7,stroke:#7b1fa2
    style HANDLER fill:#c8e6c9,stroke:#2e7d32
    style DOMAIN fill:#fff9c4,stroke:#f9a825
    style SAVE fill:#ffccbc,stroke:#d84315
    style OUTBOX fill:#ffccbc,stroke:#d84315
    style AUDIT fill:#ffccbc,stroke:#d84315
    style SQL fill:#fff176,stroke:#f9a825
    style COMMIT fill:#a5d6a7,stroke:#2e7d32
    style RESP fill:#b3e5fc,stroke:#0288d1
```

---

## Flow chi tiết: Async — Đồng bộ sang Query Service

> Phần này xảy ra **sau** khi client đã nhận response. Client **không cần chờ**.

```mermaid
flowchart LR
    %% Write Side - Outbox
    subgraph WriteSide ["✍️ Write Side"]
        direction TB
        SQL[("🗄️ SQL Server<br>OutboxMessages<br>ProcessedOnUtc = null")]
        Quartz["⏰ <b>Bước 9: Quartz Job</b><br>ProcessOutboxMessagesJob<br>Poll mỗi ~100μs<br>Đọc tối đa 20 messages<br>Deserialize → IDomainEvent<br><br><i>File: DistributedSystem.Infrastructure/<br>BackgroundJobs/ProcessOutboxMessagesJob.cs</i>"]
        MassTransit["🚌 MassTransit<br>IPublishEndpoint.Publish()<br>Newtonsoft serializer<br>Kebab-case topology"]
        Done["✅ Đánh dấu<br>ProcessedOnUtc = UtcNow<br>SaveChangesAsync()"]

        SQL -->|"SELECT WHERE<br>ProcessedOnUtc IS NULL"| Quartz
        Quartz -->|"switch(Type)<br>→ Publish(ProductCreated)"| MassTransit
        Quartz -.->|"Sau khi publish thành công"| Done
        Done -.->|"UPDATE OutboxMessages"| SQL
    end

    %% Message Broker
    subgraph Broker ["🐇 RabbitMQ"]
        direction TB
        Exchange["Exchange<br>product-created<br>(kebab-case)"]
        Queue["Queue<br>product-created-consumer"]

        Exchange --> Queue
    end

    %% Read Side
    subgraph ReadSide ["📖 Read Side — Query API"]
        direction TB
        Consumer["📥 <b>Bước 10: ProductCreatedConsumer</b><br>Kế thừa Consumer&lt;ProductCreated&gt;<br><br><i>File: Query.Infrastructure/Consumer/ProductConsumer.cs</i>"]

        subgraph Idempotency ["🔄 Idempotency Check"]
            direction TB
            Check{"EventId đã<br>tồn tại trong<br>MongoDB?"}
            Skip["⏭️ BỎ QUA<br>(đã xử lý rồi)"]
            Process["▶️ Tiếp tục xử lý"]
        end

        ProjectionHandler["📊 <b>Bước 11: ProjectProductDetails...<br>EventHandler</b><br>new ProductProjection {<br>  DocumentId = request.Id,<br>  Name, Price, Description<br>}<br>InsertOneAsync(product)<br><br><i>File: Query.Application/UseCases/V1/Commands/<br>ProjectProductDetailsWhenProductChanged<br>EventHandler.cs</i>"]

        SaveEvent["💾 Lưu EventProjection<br>{ EventId, Name, Type }<br>→ MongoDB Events collection"]

        MongoDB[("🍃 MongoDB<br><b>Products</b> collection<br><b>Events</b> collection")]

        Consumer --> Check
        Check -->|"Đã tồn tại"| Skip
        Check -->|"Chưa tồn tại"| Process
        Process -->|"ISender.Send(event)"| ProjectionHandler
        ProjectionHandler -->|"InsertOneAsync"| MongoDB
        ProjectionHandler --> SaveEvent
        SaveEvent -->|"InsertOneAsync"| MongoDB
    end

    %% Cross-boundary connections
    MassTransit -->|"Publish message"| Exchange
    Queue -->|"Deliver message"| Consumer

    %% Styling
    style WriteSide fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
    style Broker fill:#ffccbc,stroke:#d84315,stroke-width:2px
    style ReadSide fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
    style Idempotency fill:#fff3e0,stroke:#ef6c00,stroke-width:1px
    style SQL fill:#fff176,stroke:#f9a825
    style MongoDB fill:#c8e6c9,stroke:#2e7d32
    style Skip fill:#ef9a9a,stroke:#c62828
    style Process fill:#a5d6a7,stroke:#2e7d32
```

---

## Sequence Diagram

```mermaid
sequenceDiagram
    autonumber
    participant C as 👤 Client
    participant MW as 🛡️ ExceptionHandling<br>Middleware
    participant EP as 🌐 Carter Endpoint<br>ProductApi
    participant VAL as ✅ Validation<br>Behavior
    participant PERF as ⏱️ Performance<br>Behavior
    participant TX as 🔒 Transaction<br>Behavior
    participant H as 📦 Command<br>Handler
    participant D as 🏛️ Product<br>Entity
    participant EF as 💾 EF Core<br>Interceptors
    participant SQL as 🗄️ SQL Server

    Note over C,SQL: ━━━ SYNCHRONOUS — Trong cùng HTTP Request ━━━

    C->>+MW: POST /api/v1/products<br>{name, price, description}
    MW->>+EP: next(context)
    EP->>+VAL: ISender.Send(CreateProductCommand)

    Note over VAL: Không có validator<br>→ skip validation
    VAL->>+PERF: next()

    PERF->>PERF: _timer.Start()
    PERF->>+TX: next()

    Note over TX: IsCommand() → true<br>BeginTransactionAsync()
    TX->>+H: next() — trong transaction

    H->>+D: Product.CreateProduct(guid, name, price, desc)
    Note over D: Validate name.Length ≤ 50<br>new Product(...)<br>RaiseDomainEvent(ProductCreated)
    D-->>-H: return product (có event trong memory)

    H->>H: _productRepository.Add(product)<br>→ DbContext.Add()
    H-->>-TX: return Result.Success()

    Note over TX: _context.SaveChangesAsync()
    TX->>+EF: SavingChangesAsync()

    Note over EF: 📤 OutboxInterceptor:<br>Scan ChangeTracker<br>→ GetDomainEvents()<br>→ ClearDomainEvents()<br>→ Serialize to JSON<br>→ AddRange(OutboxMessage)
    Note over EF: 📅 AuditableInterceptor:<br>State = Added<br>→ CreatedOnUtc = UtcNow

    EF->>SQL: INSERT INTO Products (...)<br>INSERT INTO OutboxMessages (...)
    SQL-->>EF: OK
    EF-->>-TX: SaveChanges completed

    Note over TX: transaction.CommitAsync()
    TX->>SQL: COMMIT TRANSACTION
    SQL-->>TX: OK ✅

    TX-->>-PERF: return Result.Success()
    PERF->>PERF: _timer.Stop()<br>(log nếu > 5s)
    PERF-->>-VAL: return response
    VAL-->>-EP: return response

    Note over EP: result.IsSuccess → Results.Ok(result)
    EP-->>-MW: HTTP 200 OK
    MW-->>-C: { isSuccess: true, error: {code:"", message:""} }

    Note over C,SQL: ━━━━━━━━ CLIENT ĐÃ NHẬN RESPONSE ━━━━━━━━
```

```mermaid
sequenceDiagram
    autonumber
    participant SQL as 🗄️ SQL Server<br>OutboxMessages
    participant QZ as ⏰ Quartz Job<br>ProcessOutbox
    participant MT as 🚌 MassTransit
    participant RMQ as 🐇 RabbitMQ
    participant CSM as 📥 Product<br>CreatedConsumer
    participant PH as 📊 Projection<br>Handler
    participant MDB as 🍃 MongoDB

    Note over SQL,MDB: ━━━ ASYNCHRONOUS — Sau khi client nhận response ━━━

    loop Mỗi ~100μs
        QZ->>SQL: SELECT TOP 20 FROM OutboxMessages<br>WHERE ProcessedOnUtc IS NULL<br>ORDER BY OccurredOnUtc
        SQL-->>QZ: OutboxMessage[]
    end

    Note over QZ: Deserialize JSON<br>→ IDomainEvent<br>switch(Type.Name)<br>→ ProductCreated

    QZ->>MT: _publishEndpoint.Publish(productCreated)
    MT->>RMQ: Publish → Exchange: product-created
    RMQ->>CSM: Deliver message từ Queue

    Note over CSM: Idempotency Check:<br>FindOneAsync(EventId)

    CSM->>MDB: Tìm EventProjection theo EventId
    MDB-->>CSM: null (chưa tồn tại)

    CSM->>+PH: ISender.Send(ProductCreated)

    Note over PH: new ProductProjection {<br>  DocumentId = request.Id,<br>  Name, Price, Description<br>}
    PH->>MDB: InsertOneAsync(ProductProjection)
    MDB-->>PH: OK ✅
    PH-->>-CSM: Result.Success()

    CSM->>MDB: InsertOneAsync(EventProjection)<br>{EventId, Name, Type}
    MDB-->>CSM: OK ✅

    Note over QZ: outboxMessage.ProcessedOnUtc = UtcNow
    QZ->>SQL: SaveChangesAsync()<br>UPDATE OutboxMessages SET ProcessedOnUtc = ...
    SQL-->>QZ: OK ✅

    Note over SQL,MDB: ✅ Data đã đồng bộ xong — Eventual Consistency
```

---

## Error Flow

```mermaid
flowchart TB
    Start(("🚀 Request"))

    subgraph ErrorPaths ["❌ Các trường hợp lỗi"]
        direction TB

        E1["<b>Validation Error</b><br>FluentValidation thất bại<br>(nếu có validator)"]
        R1["HTTP 400<br>ProblemDetails + Error[]<br>qua HandlerFailure()"]

        E2["<b>Domain Exception</b><br>name.Length > 50<br>→ ProductFieldException"]
        R2["HTTP 406<br>Bắt bởi ExceptionHandlingMiddleware"]

        E3["<b>Not Found</b><br>NotFoundException"]
        R3["HTTP 404<br>Bắt bởi ExceptionHandlingMiddleware"]

        E4["<b>Unexpected Error</b><br>Bất kỳ Exception nào khác"]
        R4["HTTP 500<br>{ title: 'Server Error', detail: '...' }"]

        E1 --> R1
        E2 --> R2
        E3 --> R3
        E4 --> R4
    end

    OK["<b>Happy Path</b><br>Không có lỗi"]
    R0["HTTP 200 OK<br>{ isSuccess: true }"]

    Start --> OK
    Start --> ErrorPaths
    OK --> R0

    style ErrorPaths fill:#ffebee,stroke:#c62828,stroke-width:2px
    style OK fill:#e8f5e9,stroke:#2e7d32
    style R0 fill:#c8e6c9,stroke:#2e7d32
    style R1 fill:#ffcdd2,stroke:#c62828
    style R2 fill:#ffcdd2,stroke:#c62828
    style R3 fill:#ffcdd2,stroke:#c62828
    style R4 fill:#ffcdd2,stroke:#c62828
```

---

## Chi tiết từng bước

### Bước 1 — Client gửi HTTP Request

```
POST /api/v1/products
Content-Type: application/json

{
  "name": "Laptop Dell XPS 15",
  "price": 1500.00,
  "description": "High-performance laptop"
}
```

Request đi vào **Command API** (chạy ở `DistributedSystem.API`, mặc định port `3000`).

---

### Bước 2 — ExceptionHandlingMiddleware

**File:** `src/DistributedSystem.API/Middleware/ExceptionHandlingMiddleware.cs`

```csharp
public async Task InvokeAsync(HttpContext context, RequestDelegate next)
{
    try
    {
        await next(context);   // ← Đi tiếp vào pipeline
    }
    catch (Exception e)
    {
        _logger.LogError(e, e.Message);
        await HandleExceptionAsync(context, e);  // ← Trả JSON error
    }
}
```

**Vai trò:** Bọc toàn bộ pipeline trong try/catch. Nếu bất kỳ bước nào throw exception,
middleware sẽ log lỗi và trả response JSON có `title`, `status`, `detail` cho client.

| Exception type              | HTTP Status |
|-----------------------------|-------------|
| `ProductFieldException`     | 406         |
| `BadRequestException`       | 400         |
| `NotFoundException`         | 404         |
| `FormatException`           | 422         |
| Tất cả exception khác       | 500         |

---

### Bước 3 — Carter Endpoint (Presentation Layer)

**File:** `src/DistributedSystem.Presentation/APIs/Products/ProductApi.cs`

```csharp
public class ProductApi : ApiEndpoint, ICarterModule
{
    public void AddRoutes(IEndpointRouteBuilder app)
    {
        var group1 = app.NewVersionedApi("products")
            .MapGroup(BaseUrl).HasApiVersion(1);

        group1.MapPost(string.Empty, CreateProductsV1);
    }

    public static async Task<IResult> CreateProductsV1(
        ISender sender,
        [FromBody] CommandV1.Command.CreateProductCommand CreateProduct)
    {
        var result = await sender.Send(CreateProduct);  // ← Gọi MediatR

        if (result.IsFailure)
            return HandlerFailure(result);  // ← Trả ProblemDetails nếu lỗi

        return Results.Ok(result);  // ← Trả 200 OK nếu thành công
    }
}
```

**Chuyện gì xảy ra:**

1. ASP.NET tự động **deserialize** JSON body thành `CreateProductCommand` record.
2. `ISender` (MediatR) được inject tự động bởi DI.
3. `sender.Send()` đẩy command vào **MediatR pipeline**.
4. Khi nhận `Result`, kiểm tra thành công hay thất bại rồi trả response.

> **Lưu ý:** Endpoint chỉ làm 2 việc: nhận request và trả response. **Không có business logic ở đây.**

---

### Bước 4 — MediatR Pipeline (3 Behaviors chạy lần lượt)

Command đi qua 3 pipeline behaviors theo thứ tự đăng ký trong DI:

```mermaid
flowchart LR
    REQ["Request"] --> V["1️⃣ Validation<br>Behavior"] --> P["2️⃣ Performance<br>Behavior"] --> T["3️⃣ Transaction<br>Behavior"] --> H["Handler"]
    H -->|"return"| T -->|"return"| P -->|"return"| V -->|"return"| RES["Response"]

    style REQ fill:#bbdefb,stroke:#1565c0
    style RES fill:#c8e6c9,stroke:#2e7d32
    style V fill:#e1bee7,stroke:#7b1fa2
    style P fill:#e1bee7,stroke:#7b1fa2
    style T fill:#e1bee7,stroke:#7b1fa2
    style H fill:#fff9c4,stroke:#f9a825
```

#### 4a. ValidationPipelineBehavior

**File:** `src/DistributedSystem.Application/Behaviors/ValidationPipelineBehavior.cs`

```csharp
public async Task<TResponse> Handle(TRequest request, RequestHandlerDelegate<TResponse> next, ...)
{
    if (!_validators.Any())
        return await next();       // ← Không có validator → bỏ qua, đi tiếp

    Error[] errors = _validators
        .Select(v => v.Validate(request))
        .SelectMany(r => r.Errors)
        .Select(f => new Error(f.PropertyName, f.ErrorMessage))
        .Distinct().ToArray();

    if (errors.Any())
        return CreateValidationResult<TResponse>(errors);  // ← Trả ValidationResult

    return await next();
}
```

**Hiện tại:** `CreateProductCommand` **chưa có** FluentValidation validator,
nên behavior **bỏ qua** và gọi `next()`.

#### 4b. PerformancePipelineBehavior

**File:** `src/DistributedSystem.Application/Behaviors/PerformancePipelineBehavior.cs`

```csharp
public async Task<TResponse> Handle(TRequest request, RequestHandlerDelegate<TResponse> next, ...)
{
    _timer.Start();
    var response = await next();   // ← Chạy handler (hoặc behavior tiếp theo)
    _timer.Stop();

    if (_timer.ElapsedMilliseconds > 5000)
        _logger.LogWarning("Long Time Running - {Name} ({ElapsedMilliseconds}ms)",
            requestName, elapsedMilliseconds);

    return response;
}
```

**Vai trò:** Đo thời gian. Nếu handler chạy **> 5 giây** → log warning. Không ảnh hưởng logic.

#### 4c. TransactionPipelineBehavior (QUAN TRỌNG)

**File:** `src/DistributedSystem.Application/Behaviors/TransactionPipelineBehavior.cs`

```csharp
public async Task<TResponse> Handle(TRequest request, RequestHandlerDelegate<TResponse> next, ...)
{
    if (!IsCommand())        // ← Nếu là Query → bỏ qua transaction
        return await next();

    var strategy = _context.Database.CreateExecutionStrategy();
    return await strategy.ExecuteAsync(async () =>
    {
        await using var transaction = await _context.Database.BeginTransactionAsync();
        {
            var response = await next();              // ← GỌI HANDLER
            await _context.SaveChangesAsync();        // ← LƯU VÀO DB (trigger interceptors)
            await transaction.CommitAsync();           // ← COMMIT TRANSACTION
            return response;
        }
    });
}

private bool IsCommand() => typeof(TRequest).Name.EndsWith("Command");
```

**Đây là behavior quan trọng nhất.** Nó:

1. Kiểm tra request có phải Command không (tên kết thúc bằng `"Command"`).
2. Tạo **EF execution strategy** (hỗ trợ retry khi SQL Server bị lỗi tạm thời).
3. Mở **transaction**.
4. Gọi `next()` → **chạy handler** (bước 5).
5. Gọi `SaveChangesAsync()` → **trigger 2 interceptors** (bước 6).
6. **Commit** transaction → Product + OutboxMessage được lưu **nguyên tử** (atomic).

---

### Bước 5 — CreateProductCommandHandler (Application Layer)

**File:** `src/DistributedSystem.Application/UserCases/V1/Commands/Product/CreateProductCommandHandler.cs`

```csharp
public sealed class CreateProductCommandHandler : ICommandHandler<Command.CreateProductCommand>
{
    private readonly IRepositoryBase<Product, Guid> _productRepository;

    public async Task<Result> Handle(Command.CreateProductCommand request, CancellationToken cancellationToken)
    {
        var product = Product.CreateProduct(
            Guid.NewGuid(),
            request.Name,
            request.Price,
            request.Description);

        _productRepository.Add(product);   // ← Thêm vào DbContext (chưa lưu DB)

        return Result.Success();
    }
}
```

**Chuyện gì xảy ra:**

1. Gọi **factory method** `Product.CreateProduct()` trên Domain entity.
2. Bên trong factory method, entity tự **raise domain event** `ProductCreated`.
3. `_productRepository.Add()` chỉ gọi `_dbContext.Add()` → entity ở trạng thái **Added** trong Change Tracker.
4. **Chưa lưu DB** — việc lưu do `TransactionPipelineBehavior` đảm nhận (bước 4c).

---

### Bước 6 — Domain Entity: Product.CreateProduct()

**File:** `src/DistributedSystem.Domain/Entities/Product.cs`

```csharp
public class Product : AggregateRoot<Guid>, IAuditableEntity
{
    public static Product CreateProduct(Guid id, string name, decimal price, string description)
    {
        if (name.Length > 50)
            throw new ProductFieldException(nameof(Name));  // ← Validation ở Domain

        var product = new Product(id, name, price, description);

        product.RaiseDomainEvent(new DomainEvent.ProductCreated(
            Guid.NewGuid(), product.Id,
            product.Name, product.Price,
            product.Description));     // ← RAISE DOMAIN EVENT

        return product;
    }
}
```

**Sau bước này, entity `Product` có:**
- Dữ liệu: `Id`, `Name`, `Price`, `Description`
- 1 domain event `ProductCreated` trong list `_domainEvents` (được kế thừa từ `AggregateRoot`)

> Domain event **chưa được gửi đi đâu** — nó chỉ nằm trong memory của entity.

---

### Bước 7 — EF SaveChangesAsync() → 2 Interceptors

Khi `TransactionPipelineBehavior` gọi `_context.SaveChangesAsync()`, EF Core chạy 2 interceptors
**trước khi** thực sự ghi xuống SQL Server:

#### 7a. ConvertDomainEventsToOutboxMessagesInterceptor

**File:** `src/DistributedSystem.Persistence/Interceptors/ConvertDomainEventsToOutboxMessagesInterceptor.cs`

```csharp
public override ValueTask<InterceptionResult<int>> SavingChangesAsync(...)
{
    var outboxMessages = dbContext.ChangeTracker
        .Entries<AggregateRoot<Guid>>()       // ← Tìm tất cả aggregate trong Change Tracker
        .Select(x => x.Entity)
        .SelectMany(aggregateRoot =>
        {
            var domainEvents = aggregateRoot.GetDomainEvents();
            aggregateRoot.ClearDomainEvents();  // ← Xóa event khỏi entity
            return domainEvents;
        })
        .Select(domainEvent => new OutboxMessage
        {
            Id = Guid.NewGuid(),
            OccurredOnUtc = DateTime.UtcNow,
            Type = domainEvent.GetType().Name,           // "ProductCreated"
            Content = JsonConvert.SerializeObject(       // ← Serialize toàn bộ event
                domainEvent,
                new JsonSerializerSettings { TypeNameHandling = TypeNameHandling.All })
        })
        .ToList();

    dbContext.Set<OutboxMessage>().AddRange(outboxMessages);  // ← Thêm vào cùng SaveChanges
}
```

**Kết quả:** Interceptor lấy `ProductCreated` event từ entity, serialize thành JSON,
và tạo 1 row `OutboxMessage` — row này được thêm vào **cùng SaveChanges** với `Product`.

```json
{
    "Id": "abc-123...",
    "Type": "ProductCreated",
    "Content": "{\"$type\":\"...ProductCreated,...\", \"Id\":\"...\", \"Name\":\"Laptop Dell XPS 15\", ...}",
    "OccurredOnUtc": "2026-04-08T10:00:00Z",
    "ProcessedOnUtc": null,
    "Error": null
}
```

#### 7b. UpdateAuditableEntitiesInterceptor

**File:** `src/DistributedSystem.Persistence/Interceptors/UpdateAuditableEntitiesInterceptor.cs`

```csharp
foreach (EntityEntry<IAuditableEntity> entityEntry in entries)
{
    if (entityEntry.State == EntityState.Added)
        entityEntry.Property(a => a.CreatedOnUtc).CurrentValue = DateTime.UtcNow;

    if (entityEntry.State == EntityState.Modified)
        entityEntry.Property(a => a.ModifiedOnUtc).CurrentValue = DateTime.UtcNow;
}
```

**Kết quả:** Tự động set `CreatedOnUtc = DateTime.UtcNow` cho `Product` entity (vì state = Added).

#### Sau khi 2 interceptors chạy xong:

EF Core ghi xuống **SQL Server** trong **1 transaction**:

| Table            | Action | Data                                                       |
|------------------|--------|------------------------------------------------------------|
| `Products`       | INSERT | Id, Name, Price, Description, CreatedOnUtc                 |
| `OutboxMessages` | INSERT | Id, Type="ProductCreated", Content=JSON, OccurredOnUtc     |

→ `transaction.CommitAsync()` → Cả 2 row được commit **nguyên tử**.

---

### Bước 8 — Response trả về Client

Sau khi commit thành công, execution quay ngược pipeline:

```mermaid
flowchart RL
    TX["TransactionBehavior<br>return Result.Success()"] --> PERF["PerformanceBehavior<br>log nếu chậm"] --> VAL["ValidationBehavior<br>return response"] --> EP["ProductApi<br>Results.Ok(result)"] --> C["Client<br>HTTP 200 OK"]

    style TX fill:#e1bee7,stroke:#7b1fa2
    style PERF fill:#e1bee7,stroke:#7b1fa2
    style VAL fill:#e1bee7,stroke:#7b1fa2
    style EP fill:#bbdefb,stroke:#1565c0
    style C fill:#c8e6c9,stroke:#2e7d32
```

**Client nhận được:**

```json
{
  "isSuccess": true,
  "isFailure": false,
  "error": {
    "code": "",
    "message": ""
  }
}
```

> **Nếu có lỗi** (ví dụ `name.Length > 50`), `Product.CreateProduct()` throw `ProductFieldException`,
> `ExceptionHandlingMiddleware` bắt và trả:
> ```json
> { "title": "ProductFieldException", "status": 406, "detail": "...", "errors": null }
> ```

---

### Bước 9 — Quartz Job: ProcessOutboxMessagesJob

**File:** `src/DistributedSystem.Infrastructure/BackgroundJobs/ProcessOutboxMessagesJob.cs`

Job chạy **liên tục** (trigger mỗi 100 microseconds), thực hiện:

```csharp
public async Task Execute(IJobExecutionContext context)
{
    // 1. Đọc tối đa 20 message chưa xử lý
    List<OutboxMessage> messages = await _dbContext
        .Set<OutboxMessage>()
        .Where(m => m.ProcessedOnUtc == null)
        .OrderBy(m => m.OccurredOnUtc)
        .Take(20)
        .ToListAsync();

    foreach (OutboxMessage outboxMessage in messages)
    {
        // 2. Deserialize event
        IDomainEvent? domainEvent = JsonConvert.DeserializeObject<IDomainEvent>(
            outboxMessage.Content,
            new JsonSerializerSettings { TypeNameHandling = TypeNameHandling.All });

        // 3. Publish qua MassTransit theo loại event
        switch (domainEvent.GetType().Name)
        {
            case "ProductCreated":
                var productCreated = JsonConvert.DeserializeObject<DomainEvent.ProductCreated>(...);
                await _publishEndpoint.Publish(productCreated);   // ← GỬI QUA RABBITMQ
                break;
            // ... ProductUpdated, ProductDeleted tương tự
        }

        // 4. Đánh dấu đã xử lý
        outboxMessage.ProcessedOnUtc = DateTime.UtcNow;
    }

    await _dbContext.SaveChangesAsync();  // ← Cập nhật ProcessedOnUtc
}
```

---

### Bước 10 — MassTransit Consumer (Query Service)

**File:** `src/Query/Query.Infrastructure/Consumer/ProductConsumer.cs`
**File:** `src/Query/Query.Infrastructure/Abstractions/Consumer.cs`

```csharp
public abstract class Consumer<TMessage> : IConsumer<TMessage>
    where TMessage : class, IDomainEvent
{
    public async Task Consume(ConsumeContext<TMessage> context)
    {
        // 1. Kiểm tra idempotency: event này đã xử lý chưa?
        var eventProjection = await _eventRepository
            .FindOneAsync(e => e.EventId == context.Message.IdEvent);

        if (eventProjection is null)
        {
            // 2. Chưa xử lý → gửi vào MediatR (Query side)
            await Sender.Send(context.Message);

            // 3. Lưu EventProjection để không xử lý lại
            eventProjection = new EventProjection()
            {
                EventId = context.Message.IdEvent,
                Name = context.Message.GetType().Name,
                Type = context.Message.GetType().Name
            };
            await _eventRepository.InsertOneAsync(eventProjection);
        }
        // Nếu đã tồn tại → bỏ qua (idempotent)
    }
}
```

**Idempotency:** Nếu cùng 1 event được gửi 2 lần (do retry), consumer kiểm tra `EventId`
trong MongoDB collection `Events`. Nếu đã tồn tại → skip. Đảm bảo **exactly-once processing**.

---

### Bước 11 — Projection Handler: Ghi vào MongoDB

**File:** `src/Query/Query.Application/UseCases/V1/Commands/ProjectProductDetailsWhenProductChangedEventHandler.cs`

```csharp
public async Task<Result> Handle(DomainEvent.ProductCreated request, CancellationToken cancellationToken)
{
    var product = new ProductProjection()
    {
        DocumentId = request.Id,           // ← Giữ nguyên Product.Id từ SQL Server
        Name = request.Name,
        Price = request.Price,
        Description = request.Description,
    };

    await _productRepository.InsertOneAsync(product);   // ← INSERT VÀO MONGODB

    return Result.Success();
}
```

**Kết quả cuối cùng trong MongoDB:**

```json
// Collection: Products
{
  "_id": "ObjectId(...)",
  "DocumentId": "guid-cua-product",
  "Name": "Laptop Dell XPS 15",
  "Price": 1500.00,
  "Description": "High-performance laptop",
  "CreatedOnUtc": "2026-04-08T10:00:01Z",
  "ModifiedOnUtc": null
}

// Collection: Events (idempotency tracking)
{
  "_id": "ObjectId(...)",
  "EventId": "guid-cua-event",
  "Name": "ProductCreated",
  "Type": "ProductCreated"
}
```

---

## Tóm tắt: File nào liên quan?

| # | Bước | Layer | File |
|---|------|-------|------|
| 1 | HTTP Entry | API | `DistributedSystem.API/Program.cs` |
| 2 | Exception Middleware | API | `DistributedSystem.API/Middleware/ExceptionHandlingMiddleware.cs` |
| 3 | Endpoint routing | Presentation | `DistributedSystem.Presentation/APIs/Products/ProductApi.cs` |
| 4 | Response helper | Presentation | `DistributedSystem.Presentation/Abstractions/ApiEndpoint.cs` |
| 5 | Command definition | Contract | `DistributedSystem.Contract/Services/V1/Product/Command.cs` |
| 6 | Domain Event definition | Contract | `DistributedSystem.Contract/Services/V1/Product/DomainEvent.cs` |
| 7 | Result wrapper | Contract | `DistributedSystem.Contract/Abstractions/Shared/Result.cs` |
| 8 | Validation behavior | Application | `DistributedSystem.Application/Behaviors/ValidationPipelineBehavior.cs` |
| 9 | Performance behavior | Application | `DistributedSystem.Application/Behaviors/PerformancePipelineBehavior.cs` |
| 10 | Transaction behavior | Application | `DistributedSystem.Application/Behaviors/TransactionPipelineBehavior.cs` |
| 11 | Command handler | Application | `DistributedSystem.Application/UserCases/V1/Commands/Product/CreateProductCommandHandler.cs` |
| 12 | Product entity | Domain | `DistributedSystem.Domain/Entities/Product.cs` |
| 13 | AggregateRoot base | Domain | `DistributedSystem.Domain/Abstractions/Aggregates/AggregateRoot.cs` |
| 14 | Repository interface | Domain | `DistributedSystem.Domain/Abstractions/Repositories/IRepositoryBase.cs` |
| 15 | Repository impl | Persistence | `DistributedSystem.Persistence/Repositories/RepositoryBase.cs` |
| 16 | DbContext | Persistence | `DistributedSystem.Persistence/ApplicationDbContext.cs` |
| 17 | Outbox interceptor | Persistence | `DistributedSystem.Persistence/Interceptors/ConvertDomainEventsToOutboxMessagesInterceptor.cs` |
| 18 | Auditable interceptor | Persistence | `DistributedSystem.Persistence/Interceptors/UpdateAuditableEntitiesInterceptor.cs` |
| 19 | OutboxMessage entity | Persistence | `DistributedSystem.Persistence/Outbox/OutboxMessage.cs` |
| 20 | Quartz job | Infrastructure | `DistributedSystem.Infrastructure/BackgroundJobs/ProcessOutboxMessagesJob.cs` |
| 21 | MassTransit setup | Infrastructure | `DistributedSystem.Infrastructure/DependencyInjection/Extensions/ServiceCollectionExtensions.cs` |
| 22 | Consumer | Query.Infra | `Query.Infrastructure/Consumer/ProductConsumer.cs` |
| 23 | Consumer base | Query.Infra | `Query.Infrastructure/Abstractions/Consumer.cs` |
| 24 | Projection handler | Query.App | `Query.Application/UseCases/V1/Commands/ProjectProductDetailsWhenProductChangedEventHandler.cs` |
| 25 | ProductProjection | Query.Domain | `Query.Domain/Entities/ProductProjection.cs` |
| 26 | EventProjection | Query.Domain | `Query.Domain/Entities/EventProjection.cs` |
| 27 | Mongo repository | Query.Persistence | `Query.Persistence/Repositories/MongoRepository.cs` |

---

## Câu hỏi thường gặp

**Q: Tại sao không publish event trực tiếp từ handler mà phải qua Outbox?**
> Để đảm bảo **consistency**. Nếu publish trực tiếp mà DB commit thất bại → event đã gửi nhưng data không tồn tại.
> Outbox pattern đảm bảo event và data được lưu trong **cùng 1 transaction**.

**Q: Tại sao cần idempotency check ở Consumer?**
> RabbitMQ có thể gửi lại message khi consumer bị timeout hoặc crash. Nếu không check,
> product có thể bị insert 2 lần vào MongoDB.

**Q: `Result.Success()` trả về gì cho client?**
> HTTP 200 với JSON: `{ "isSuccess": true, "isFailure": false, "error": { "code": "", "message": "" } }`.

**Q: Nếu name quá 50 ký tự thì sao?**
> `Product.CreateProduct()` throw `ProductFieldException` → `ExceptionHandlingMiddleware` bắt → HTTP 406.

**Q: Khi nào data xuất hiện ở Query Service (MongoDB)?**
> Phụ thuộc vào Quartz Job interval (hiện tại ~100μs) + thời gian RabbitMQ deliver.
> Thường trong vài milliseconds đến vài giây. Đây là **eventual consistency**.
