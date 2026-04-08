# So sánh SQL-SERVER-STRATEGY-1 vs SQL-SERVER-STRATEGY-2

> Hai chiến lược quản lý transaction trong dự án, ảnh hưởng đến **2 file cùng lúc**.
> Hiện tại **STRATEGY-1 đang active**, STRATEGY-2 bị comment out.

---

## Tổng quan nhanh

```mermaid
flowchart TB
    subgraph S1 ["✅ STRATEGY-1 — EF Core Execution Strategy (ĐANG DÙNG)"]
        direction LR
        S1_DI["Persistence DI:<br>SqlServerRetryingExecutionStrategy<br>+ AddInterceptors()"]
        S1_TX["TransactionBehavior:<br>CreateExecutionStrategy()<br>BeginTransactionAsync()<br>_context.SaveChangesAsync()<br>CommitAsync()"]
        S1_INT["EF Interceptors:<br>OutboxInterceptor<br>AuditableInterceptor"]

        S1_DI --> S1_TX
        S1_TX --> S1_INT
    end

    subgraph S2 ["💤 STRATEGY-2 — TransactionScope + UnitOfWork (COMMENT OUT)"]
        direction LR
        S2_DI["Persistence DI:<br>SQL Server đơn giản<br>KHÔNG có ExecutionStrategy<br>KHÔNG có Interceptors"]
        S2_TX["TransactionBehavior:<br>new TransactionScope()<br>_unitOfWork.SaveChangesAsync()<br>transaction.Complete()<br>_unitOfWork.DisposeAsync()"]
        S2_UOW["EFUnitOfWork:<br>ConvertDomainEventsToOutboxMessages()<br>UpdateAuditableEntities()<br>(logic nằm trong UoW)"]

        S2_DI --> S2_TX
        S2_TX --> S2_UOW
    end

    style S1 fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
    style S2 fill:#fff3e0,stroke:#ef6c00,stroke-width:2px
```

---

## STRATEGY-1 — EF Core Execution Strategy + Explicit Transaction

### Ở Persistence DI (đăng ký DbContext)

```csharp
// ServiceCollectionExtensions.cs (line 28–47)
builder
    .UseSqlServer(
        connectionString: ...,
        sqlServerOptionsAction: optionsBuilder
            => optionsBuilder.ExecutionStrategy(
                dependencies => new SqlServerRetryingExecutionStrategy(
                    dependencies: dependencies,
                    maxRetryCount: options.CurrentValue.MaxRetryCount,     // Retry tự động
                    maxRetryDelay: options.CurrentValue.MaxRetryDelay,
                    errorNumbersToAdd: options.CurrentValue.ErrorNumbersToAdd))
                .MigrationsAssembly(...))
    .AddInterceptors(outboxInterceptor, auditableInterceptor);  // ← INTERCEPTORS ở đây
```

**Điểm quan trọng:**
- Cấu hình `SqlServerRetryingExecutionStrategy` — EF Core **tự động retry** khi gặp lỗi tạm thời (transient errors: timeout, deadlock, connection drop).
- Đăng ký 2 **EF Interceptors** trực tiếp vào DbContext pipeline.

### Ở TransactionPipelineBehavior

```csharp
// TransactionPipelineBehavior.cs (line 27–43)
var strategy = _context.Database.CreateExecutionStrategy();
return await strategy.ExecuteAsync(async () =>
{
    await using var transaction = await _context.Database.BeginTransactionAsync();
    {
        var response = await next();              // Chạy handler
        await _context.SaveChangesAsync();        // Interceptors chạy TẠI ĐÂY
        await transaction.CommitAsync();           // Commit
        return response;
    }
});
```

### Luồng thực thi STRATEGY-1

```mermaid
sequenceDiagram
    participant TB as TransactionBehavior
    participant EF as EF Core
    participant INT as Interceptors
    participant SQL as SQL Server

    TB->>EF: CreateExecutionStrategy()
    Note over EF: Wrap toàn bộ block<br>trong retry logic

    TB->>EF: BeginTransactionAsync()
    EF->>SQL: BEGIN TRANSACTION

    TB->>TB: next() → chạy Handler<br>repo.Add(product)

    TB->>EF: SaveChangesAsync()
    Note over EF: TRƯỚC KHI ghi DB,<br>gọi Interceptors

    EF->>INT: OutboxInterceptor.SavingChangesAsync()
    Note over INT: Scan ChangeTracker<br>→ Lấy DomainEvents<br>→ Tạo OutboxMessage rows<br>→ AddRange vào SaveChanges

    EF->>INT: AuditableInterceptor.SavingChangesAsync()
    Note over INT: Set CreatedOnUtc / ModifiedOnUtc

    EF->>SQL: INSERT Products (...)<br>INSERT OutboxMessages (...)
    SQL-->>EF: OK

    TB->>EF: CommitAsync()
    EF->>SQL: COMMIT TRANSACTION
    SQL-->>EF: OK ✅

    Note over TB,SQL: Nếu SQL lỗi tạm thời,<br>ExecutionStrategy sẽ RETRY<br>toàn bộ block từ đầu
```

---

## STRATEGY-2 — TransactionScope + UnitOfWork

### Ở Persistence DI (đăng ký DbContext)

```csharp
// ServiceCollectionExtensions.cs (line 49–61) — COMMENT OUT
builder
    .UseSqlServer(
        connectionString: ...,
        sqlServerOptionsAction: optionsBuilder
            => optionsBuilder
                .MigrationsAssembly(...));
// ❌ KHÔNG có ExecutionStrategy
// ❌ KHÔNG có AddInterceptors()
```

**Điểm quan trọng:**
- SQL Server config **đơn giản**, không có retry strategy.
- **Không đăng ký Interceptors** — logic outbox + audit nằm ở chỗ khác.

### Ở TransactionPipelineBehavior

```csharp
// TransactionPipelineBehavior.cs (line 45–57) — COMMENT OUT
using (var transaction = new TransactionScope(TransactionScopeAsyncFlowOption.Enabled))
{
    var response = await next();                              // Chạy handler
    await _unitOfWork.SaveChangesAsync(cancellationToken);    // UoW lưu DB
    transaction.Complete();                                    // Mark complete
    await _unitOfWork.DisposeAsync();                         // Dispose
    return response;
}
```

### Ở EFUnitOfWork (logic outbox + audit nằm ở đây)

```csharp
// EFUnitOfWork.cs (line 17–22)
public async Task SaveChangesAsync(CancellationToken cancellationToken = default)
{
    //ConvertDomainEventsToOutboxMessages();   // ← Bị comment, nhưng logic có sẵn
    //UpdateAuditableEntities();                // ← Bị comment, nhưng logic có sẵn
    await _dbContext.SaveChangesAsync();
}
```

### Luồng thực thi STRATEGY-2

```mermaid
sequenceDiagram
    participant TB as TransactionBehavior
    participant TS as TransactionScope
    participant UOW as EFUnitOfWork
    participant EF as EF Core
    participant SQL as SQL Server

    TB->>TS: new TransactionScope<br>(AsyncFlowOption.Enabled)
    Note over TS: Tạo ambient transaction<br>.NET quản lý

    TB->>TB: next() → chạy Handler<br>repo.Add(product)

    TB->>UOW: SaveChangesAsync()
    Note over UOW: (Nếu uncomment)<br>ConvertDomainEventsToOutboxMessages()<br>UpdateAuditableEntities()
    UOW->>EF: _dbContext.SaveChangesAsync()
    EF->>SQL: INSERT Products (...)
    SQL-->>EF: OK

    TB->>TS: transaction.Complete()
    Note over TS: Đánh dấu transaction<br>thành công → auto commit<br>khi Dispose

    TB->>UOW: DisposeAsync()
    UOW->>EF: _dbContext.DisposeAsync()

    Note over TS: TransactionScope.Dispose()<br>→ COMMIT (nếu Complete đã gọi)<br>→ ROLLBACK (nếu chưa Complete)
```

---

## Bảng so sánh chi tiết

| Tiêu chí | STRATEGY-1 (Active) | STRATEGY-2 (Comment out) |
|-----------|---------------------|--------------------------|
| **Transaction type** | EF Core explicit transaction (`BeginTransactionAsync`) | .NET `TransactionScope` (ambient transaction) |
| **Retry khi lỗi tạm thời** | ✅ Có — `SqlServerRetryingExecutionStrategy` tự động retry toàn bộ block | ❌ Không — lỗi = fail ngay |
| **Outbox + Audit logic** | Nằm trong **EF Interceptors** (tách biệt, SRP) | Nằm trong **EFUnitOfWork** (coupled) |
| **Interceptors đăng ký?** | ✅ Có — `AddInterceptors(outbox, auditable)` | ❌ Không — phải tự gọi trong UoW |
| **Ai gọi SaveChanges?** | `TransactionBehavior` gọi `_context.SaveChangesAsync()` trực tiếp | `IUnitOfWork.SaveChangesAsync()` (qua abstraction) |
| **Distributed transaction?** | ❌ Không hỗ trợ (single DbContext) | ✅ Có thể — `TransactionScope` hỗ trợ nhiều DbContext/resource (DTC) |
| **Clean Architecture?** | ⚠️ Vi phạm — Behavior (Application layer) inject `ApplicationDbContext` (Persistence layer) | ✅ Tốt hơn — chỉ inject `IUnitOfWork` (abstraction từ Domain) |
| **Tương thích async?** | ✅ Native — EF Core quản lý | ⚠️ Cần `TransactionScopeAsyncFlowOption.Enabled` (dễ quên) |
| **Khi nào commit?** | Gọi `CommitAsync()` rõ ràng | `TransactionScope.Dispose()` auto commit nếu đã gọi `Complete()` |
| **Rollback?** | Transaction tự rollback khi exception (không gọi Commit) | TransactionScope tự rollback khi Dispose mà chưa Complete |

---

## Phân tích ưu/nhược điểm

### STRATEGY-1 — Ưu điểm

```mermaid
flowchart LR
    subgraph Pros ["✅ Ưu điểm STRATEGY-1"]
        direction TB
        P1["🔄 Auto-retry<br>SQL Server transient errors<br>(timeout, deadlock, connection drop)"]
        P2["📤 Interceptors tách biệt<br>Outbox + Audit = riêng file<br>Đúng Single Responsibility"]
        P3["🎯 Explicit control<br>BeginTransaction → SaveChanges → Commit<br>Rõ ràng từng bước"]
        P4["⚡ Interceptors auto-fire<br>Bất kỳ chỗ nào gọi SaveChanges<br>đều chạy outbox + audit"]
    end
    style Pros fill:#e8f5e9,stroke:#2e7d32
```

### STRATEGY-1 — Nhược điểm

```mermaid
flowchart LR
    subgraph Cons ["❌ Nhược điểm STRATEGY-1"]
        direction TB
        C1["⚠️ Vi phạm Clean Architecture<br>Application layer inject<br>ApplicationDbContext (concrete class)<br>thay vì abstraction"]
        C2["🔒 Chỉ 1 DbContext<br>Không hỗ trợ distributed<br>transaction nhiều database"]
        C3["🔁 Retry toàn bộ block<br>Nếu logic phức tạp + side effects<br>retry có thể gây duplicate"]
    end
    style Cons fill:#ffebee,stroke:#c62828
```

### STRATEGY-2 — Ưu điểm

```mermaid
flowchart LR
    subgraph Pros ["✅ Ưu điểm STRATEGY-2"]
        direction TB
        P1["🏛️ Clean Architecture<br>Chỉ inject IUnitOfWork<br>(abstraction từ Domain layer)"]
        P2["🌐 Distributed Transaction<br>TransactionScope hỗ trợ<br>nhiều DbContext / nhiều DB"]
        P3["📦 UnitOfWork pattern<br>Gom SaveChanges + business logic<br>vào 1 chỗ"]
    end
    style Pros fill:#e8f5e9,stroke:#2e7d32
```

### STRATEGY-2 — Nhược điểm

```mermaid
flowchart LR
    subgraph Cons ["❌ Nhược điểm STRATEGY-2"]
        direction TB
        C1["❌ Không có retry<br>SQL lỗi tạm thời = fail ngay<br>Không resilient"]
        C2["⚠️ TransactionScope phức tạp<br>Dễ quên AsyncFlowOption<br>DTC overhead cho distributed"]
        C3["🔗 Logic coupled<br>Outbox + Audit nằm trong UoW<br>Vi phạm SRP"]
        C4["⚠️ Interceptors không chạy<br>Vì không đăng ký<br>→ phải tự gọi trong UoW"]
    end
    style Cons fill:#ffebee,stroke:#c62828
```

---

## Tại sao dự án chọn STRATEGY-1?

```mermaid
flowchart TB
    Q{"Tại sao chọn<br>STRATEGY-1?"}

    R1["1️⃣ Outbox Pattern cần Interceptor<br>Interceptor đảm bảo MỌI SaveChanges<br>đều tự động capture domain events<br>→ không bao giờ miss event"]
    R2["2️⃣ Retry resilience<br>SQL Server trong Docker/Cloud<br>hay bị transient errors<br>→ cần auto-retry"]
    R3["3️⃣ Single database<br>Dự án chỉ có 1 SQL Server<br>→ không cần distributed transaction<br>→ TransactionScope thừa"]
    R4["4️⃣ Atomic outbox<br>Product + OutboxMessage<br>PHẢI trong cùng 1 transaction<br>→ Explicit transaction rõ ràng hơn"]

    Q --> R1
    Q --> R2
    Q --> R3
    Q --> R4

    style Q fill:#bbdefb,stroke:#1565c0
    style R1 fill:#c8e6c9,stroke:#2e7d32
    style R2 fill:#c8e6c9,stroke:#2e7d32
    style R3 fill:#c8e6c9,stroke:#2e7d32
    style R4 fill:#c8e6c9,stroke:#2e7d32
```

---

## Trade-off chính: Clean Architecture vs Pragmatism

STRATEGY-1 **vi phạm** Clean Architecture vì Application layer inject `ApplicationDbContext` (concrete class từ Persistence layer):

```csharp
// TransactionPipelineBehavior.cs — line 13
private readonly ApplicationDbContext _context; // ← Persistence layer leaks vào Application
```

Đúng ra Application layer chỉ nên biết `IUnitOfWork` (abstraction từ Domain layer):

```csharp
// TransactionPipelineBehavior.cs — line 12
private readonly IUnitOfWork _unitOfWork;       // ← Đúng Clean Architecture
```

**Nhưng trade-off được chấp nhận vì:**

1. `BeginTransactionAsync()` không có trên `IUnitOfWork` — cần truy cập `Database` property.
2. `CreateExecutionStrategy()` cũng cần `DbContext` trực tiếp.
3. Nếu muốn giữ clean, phải mở rộng `IUnitOfWork` thêm method `BeginTransactionAsync()` — thêm phức tạp mà chưa cần thiết.

> Đây là lựa chọn **pragmatic**: chấp nhận 1 chỗ vi phạm nhỏ để đổi lấy retry resilience + interceptor pattern.

---

## Khi nào nên dùng STRATEGY-2?

| Tình huống | Strategy |
|------------|----------|
| Single database + cần retry + outbox pattern | **STRATEGY-1** ✅ |
| Nhiều database / nhiều DbContext cần đồng bộ | **STRATEGY-2** (TransactionScope + DTC) |
| Microservice không cần distributed TX | **STRATEGY-1** ✅ |
| Cần tuân thủ Clean Architecture tuyệt đối | **STRATEGY-2** (chỉ inject IUnitOfWork) |
| Cloud environment (Azure SQL, AWS RDS) | **STRATEGY-1** ✅ (retry quan trọng) |
