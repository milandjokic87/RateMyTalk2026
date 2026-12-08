---
description: Unit of Work standard — generate your own IUnitOfWork + UnitOfWork over EF Core for SaveChanges and transactions; no package install.
---

# Unit of Work standards

## Why generate, not install

Do **not** add a third-party unit-of-work package. Generate these two types **in your own codebase** from the template below. The Unit of Work wraps the same scoped `AppDbContext` that your repositories use, so repository writes and the commit happen in one transaction.

## Where it lives

- Interface `IUnitOfWork` → `Application/Interfaces/`.
- Implementation `UnitOfWork` → `Infrastructure/`, constructed with the scoped `AppDbContext`.

Repositories mutate the change tracker (`Add`/`Update`/`Remove`); the Unit of Work persists it. Services never call `SaveChanges` on a `DbContext` or a repository.

## Interface

```csharp
namespace App.Application.Interfaces;

public interface IUnitOfWork
{
    Task<int> SaveChangesAsync(CancellationToken ct = default);
    Task BeginTransactionAsync(CancellationToken ct = default);
    Task CommitAsync(CancellationToken ct = default);
    Task RollbackAsync(CancellationToken ct = default);
    Task ExecuteInTransactionAsync(
        Func<CancellationToken, Task> operation, CancellationToken ct = default);
}
```

## Implementation

```csharp
using Microsoft.EntityFrameworkCore.Storage;

namespace App.Infrastructure;

public class UnitOfWork : IUnitOfWork
{
    private readonly AppDbContext _context;
    private IDbContextTransaction? _transaction;

    public UnitOfWork(AppDbContext context) => _context = context;

    public Task<int> SaveChangesAsync(CancellationToken ct = default) =>
        _context.SaveChangesAsync(ct);

    public async Task BeginTransactionAsync(CancellationToken ct = default) =>
        _transaction ??= await _context.Database.BeginTransactionAsync(ct);

    public async Task CommitAsync(CancellationToken ct = default)
    {
        try
        {
            await _context.SaveChangesAsync(ct);
            if (_transaction is not null)
                await _transaction.CommitAsync(ct);
        }
        finally
        {
            await DisposeTransactionAsync();
        }
    }

    public async Task RollbackAsync(CancellationToken ct = default)
    {
        try
        {
            if (_transaction is not null)
                await _transaction.RollbackAsync(ct);
        }
        finally
        {
            await DisposeTransactionAsync();
        }
    }

    public async Task ExecuteInTransactionAsync(
        Func<CancellationToken, Task> operation, CancellationToken ct = default)
    {
        await BeginTransactionAsync(ct);
        try
        {
            await operation(ct);
            await CommitAsync(ct);
        }
        catch
        {
            await RollbackAsync(ct);
            throw;
        }
    }

    private async Task DisposeTransactionAsync()
    {
        if (_transaction is not null)
        {
            await _transaction.DisposeAsync();
            _transaction = null;
        }
    }
}
```

## DI registration

```csharp
services.AddScoped<IUnitOfWork, UnitOfWork>();
```

Register it in the same scope as `AppDbContext` and the repositories — the shared scoped `DbContext` is what lets a repository write and the Unit of Work commit atomically.

## Usage guidance

- **Single-write path** — mutate via the repository, then save once:

  ```csharp
  _users.Add(user);
  await _unitOfWork.SaveChangesAsync(ct);
  ```

- **Multi-aggregate path** — wrap the writes so they commit or roll back together:

  ```csharp
  await _unitOfWork.ExecuteInTransactionAsync(async token =>
  {
      _orders.Add(order);
      _inventory.Update(stock);
      await _unitOfWork.SaveChangesAsync(token);
  }, ct);
  ```

- **Cross-service consistency** (write to DB + publish an event) — do **not** rely on a database transaction; use the outbox pattern in [dotnet-microservice-patterns / messaging-and-outbox](../../dotnet-microservice-patterns/reference/messaging-and-outbox.md).

## Zero-tolerance violations

| Violation | Consequence |
|-----------|-------------|
| Service or repository calling `DbContext.SaveChanges` directly | Rejected |
| Manual `try/commit/rollback` where `ExecuteInTransactionAsync` would do | Rejected in review |
| Unit of Work registered in a different scope than `AppDbContext` | Rejected |
| Leaking `IDbContextTransaction` out of the Unit of Work | Rejected |

## References

- [`repository-standards.md`](repository-standards.md) — the repository whose writes this commits.
- [`ef-core-standards.md`](ef-core-standards.md) — transaction and concurrency rules.
