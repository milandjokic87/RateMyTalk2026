---
description: Generic repository standard — generate your own IRepository<TEntity> + Repository<TEntity> over EF Core; no package install.
---

# Repository standards

## Why generate, not install

Do **not** add a third-party repository package (URF.Core, GenericRepository, etc.). Generate these two types **in your own codebase** from the template below. You own the code, carry no external dependency, and can tailor the method surface to your project. This is a standard to copy, not a library to reference.

## Where it lives

- Interface `IRepository<TEntity>` → `Application/Interfaces/` (the application layer owns the contract).
- Implementation `Repository<TEntity>` → `Infrastructure/Repositories/`, constructed with `AppDbContext`, operating over `DbSet<TEntity>` internally.
- `TEntity` is constrained to `class`.

The generic repository is the **standard** data-access shape. Prefer its explicit methods; reach for `Queryable()` only when they cannot express the query. A repository **never** calls `SaveChanges` — saving belongs to the [Unit of Work](unit-of-work-standards.md).

## Method surface

Reads default to `AsNoTracking()`. Each terminal read (except `FindAsync`) offers a consistent overload set: `(ct)`, `(predicate, ct)`, and a projected `(predicate, selector, ct)`.

### Interface

```csharp
using System.Linq.Expressions;

namespace App.Application.Interfaces;

public interface IRepository<TEntity> where TEntity : class
{
    // Reads — list-returning
    Task<List<TEntity>> ToListAsync(CancellationToken ct = default);
    Task<List<TEntity>> ToListAsync(
        Expression<Func<TEntity, bool>> predicate, CancellationToken ct = default);
    Task<List<TResult>> ToListAsync<TResult>(
        Expression<Func<TEntity, bool>> predicate,
        Expression<Func<TEntity, TResult>> selector,
        CancellationToken ct = default);
    Task<List<TEntity>> ToListAsync(
        Expression<Func<TEntity, bool>>? predicate,
        Func<IQueryable<TEntity>, IQueryable<TEntity>>? queryShaper,
        CancellationToken ct = default);

    Task<TEntity[]> ToArrayAsync(CancellationToken ct = default);
    Task<TEntity[]> ToArrayAsync(
        Expression<Func<TEntity, bool>> predicate, CancellationToken ct = default);
    Task<TResult[]> ToArrayAsync<TResult>(
        Expression<Func<TEntity, bool>> predicate,
        Expression<Func<TEntity, TResult>> selector,
        CancellationToken ct = default);

    Task<Dictionary<TKey, TEntity>> ToDictionaryAsync<TKey>(
        Func<TEntity, TKey> keySelector, CancellationToken ct = default) where TKey : notnull;
    Task<Dictionary<TKey, TValue>> ToDictionaryAsync<TKey, TValue>(
        Func<TEntity, TKey> keySelector,
        Func<TEntity, TValue> valueSelector,
        CancellationToken ct = default) where TKey : notnull;

    // Reads — single
    Task<TEntity> FirstAsync(
        Expression<Func<TEntity, bool>> predicate, CancellationToken ct = default);
    Task<TEntity?> FirstOrDefaultAsync(
        Expression<Func<TEntity, bool>> predicate, CancellationToken ct = default);
    Task<TResult?> FirstOrDefaultAsync<TResult>(
        Expression<Func<TEntity, bool>> predicate,
        Expression<Func<TEntity, TResult>> selector,
        CancellationToken ct = default);
    Task<TEntity?> SingleOrDefaultAsync(
        Expression<Func<TEntity, bool>> predicate, CancellationToken ct = default);

    // Reads — aggregates
    Task<bool> AnyAsync(CancellationToken ct = default);
    Task<bool> AnyAsync(
        Expression<Func<TEntity, bool>> predicate, CancellationToken ct = default);
    Task<bool> AllAsync(
        Expression<Func<TEntity, bool>> predicate, CancellationToken ct = default);
    Task<int> CountAsync(CancellationToken ct = default);
    Task<int> CountAsync(
        Expression<Func<TEntity, bool>> predicate, CancellationToken ct = default);

    // Read by primary key (tracking, by design)
    ValueTask<TEntity?> FindAsync(object[] keyValues, CancellationToken ct = default);

    // Escape hatch — specific cases only
    IQueryable<TEntity> Queryable();

    // Writes — no save
    void Add(TEntity entity);
    void AddRange(IEnumerable<TEntity> entities);
    void Update(TEntity entity);
    void Remove(TEntity entity);
    void RemoveRange(IEnumerable<TEntity> entities);
}
```

### Implementation

```csharp
using System.Linq.Expressions;
using Microsoft.EntityFrameworkCore;

namespace App.Infrastructure.Repositories;

public class Repository<TEntity> : IRepository<TEntity> where TEntity : class
{
    protected readonly AppDbContext Context;
    protected readonly DbSet<TEntity> Set;

    public Repository(AppDbContext context)
    {
        Context = context;
        Set = context.Set<TEntity>();
    }

    protected IQueryable<TEntity> Query() => Set.AsNoTracking();

    public Task<List<TEntity>> ToListAsync(CancellationToken ct = default) =>
        Query().ToListAsync(ct);

    public Task<List<TEntity>> ToListAsync(
        Expression<Func<TEntity, bool>> predicate, CancellationToken ct = default) =>
        Query().Where(predicate).ToListAsync(ct);

    public Task<List<TResult>> ToListAsync<TResult>(
        Expression<Func<TEntity, bool>> predicate,
        Expression<Func<TEntity, TResult>> selector,
        CancellationToken ct = default) =>
        Query().Where(predicate).Select(selector).ToListAsync(ct);

    public Task<List<TEntity>> ToListAsync(
        Expression<Func<TEntity, bool>>? predicate,
        Func<IQueryable<TEntity>, IQueryable<TEntity>>? queryShaper,
        CancellationToken ct = default)
    {
        var query = Query();
        if (predicate is not null) query = query.Where(predicate);
        if (queryShaper is not null) query = queryShaper(query);
        return query.ToListAsync(ct);
    }

    public Task<TEntity[]> ToArrayAsync(CancellationToken ct = default) =>
        Query().ToArrayAsync(ct);
    public Task<TEntity[]> ToArrayAsync(
        Expression<Func<TEntity, bool>> predicate, CancellationToken ct = default) =>
        Query().Where(predicate).ToArrayAsync(ct);
    public Task<TResult[]> ToArrayAsync<TResult>(
        Expression<Func<TEntity, bool>> predicate,
        Expression<Func<TEntity, TResult>> selector,
        CancellationToken ct = default) =>
        Query().Where(predicate).Select(selector).ToArrayAsync(ct);

    public Task<Dictionary<TKey, TEntity>> ToDictionaryAsync<TKey>(
        Func<TEntity, TKey> keySelector, CancellationToken ct = default) where TKey : notnull =>
        Query().ToDictionaryAsync(keySelector, ct);
    public Task<Dictionary<TKey, TValue>> ToDictionaryAsync<TKey, TValue>(
        Func<TEntity, TKey> keySelector,
        Func<TEntity, TValue> valueSelector,
        CancellationToken ct = default) where TKey : notnull =>
        Query().ToDictionaryAsync(keySelector, valueSelector, ct);

    public Task<TEntity> FirstAsync(
        Expression<Func<TEntity, bool>> predicate, CancellationToken ct = default) =>
        Query().FirstAsync(predicate, ct);
    public Task<TEntity?> FirstOrDefaultAsync(
        Expression<Func<TEntity, bool>> predicate, CancellationToken ct = default) =>
        Query().FirstOrDefaultAsync(predicate, ct);
    public Task<TResult?> FirstOrDefaultAsync<TResult>(
        Expression<Func<TEntity, bool>> predicate,
        Expression<Func<TEntity, TResult>> selector,
        CancellationToken ct = default) =>
        Query().Where(predicate).Select(selector).FirstOrDefaultAsync(ct);
    public Task<TEntity?> SingleOrDefaultAsync(
        Expression<Func<TEntity, bool>> predicate, CancellationToken ct = default) =>
        Query().SingleOrDefaultAsync(predicate, ct);

    public Task<bool> AnyAsync(CancellationToken ct = default) =>
        Query().AnyAsync(ct);
    public Task<bool> AnyAsync(
        Expression<Func<TEntity, bool>> predicate, CancellationToken ct = default) =>
        Query().AnyAsync(predicate, ct);
    public Task<bool> AllAsync(
        Expression<Func<TEntity, bool>> predicate, CancellationToken ct = default) =>
        Query().AllAsync(predicate, ct);
    public Task<int> CountAsync(CancellationToken ct = default) =>
        Query().CountAsync(ct);
    public Task<int> CountAsync(
        Expression<Func<TEntity, bool>> predicate, CancellationToken ct = default) =>
        Query().CountAsync(predicate, ct);

    public ValueTask<TEntity?> FindAsync(object[] keyValues, CancellationToken ct = default) =>
        Set.FindAsync(keyValues, ct);

    public IQueryable<TEntity> Queryable() => Query();

    public void Add(TEntity entity) => Set.Add(entity);
    public void AddRange(IEnumerable<TEntity> entities) => Set.AddRange(entities);
    public void Update(TEntity entity) => Set.Update(entity);
    public void Remove(TEntity entity) => Set.Remove(entity);
    public void RemoveRange(IEnumerable<TEntity> entities) => Set.RemoveRange(entities);
}
```

## Query shaping (Include / OrderBy / paging)

The `queryShaper` overload keeps `IQueryable` out of service code while still allowing `Include`, `OrderBy`, and paging:

```csharp
var recent = await _users.ToListAsync(
    predicate: u => u.Role == "user",
    queryShaper: q => q.OrderByDescending(u => u.CreatedAt).Take(20),
    ct);
```

## Escape hatch — `Queryable()`

Use `Queryable()` **only** for queries the explicit methods cannot express (complex joins, `GroupBy`, provider-specific operators). Every use must be justified in review. Do not expose the `IQueryable` from a public service method — materialize it inside the service.

## Per-entity thin extension (optional)

When a domain query is reused enough to deserve a name, extend the generic repository — do not duplicate the whole surface:

```csharp
// Application/Interfaces/IUserRepository.cs
public interface IUserRepository : IRepository<User>
{
    Task<User?> GetByEmailAsync(string email, CancellationToken ct = default);
}

// Infrastructure/Repositories/UserRepository.cs
public class UserRepository : Repository<User>, IUserRepository
{
    public UserRepository(AppDbContext context) : base(context) { }

    // Tracking read by design — callers on write paths (e.g. login) may update the returned entity.
    public Task<User?> GetByEmailAsync(string email, CancellationToken ct = default) =>
        Set.FirstOrDefaultAsync(u => u.Email == email, ct);
}
```

## DI registration

```csharp
public static IServiceCollection AddInfrastructure(
    this IServiceCollection services, IConfiguration config)
{
    services.AddScoped(typeof(IRepository<>), typeof(Repository<>));
    services.AddScoped<IUserRepository, UserRepository>();   // only if you added an extension
    services.AddScoped<IUnitOfWork, UnitOfWork>();
    return services;
}
```

## Zero-tolerance violations

| Violation | Consequence |
|-----------|-------------|
| Repository calling `SaveChanges` (saving belongs to the Unit of Work) | Rejected |
| `Queryable()` returned from a public service method | Rejected |
| Tracking read on a read-only path (bypassing `AsNoTracking()`) | Rejected |
| Repository returning entities across the service boundary without DTO projection at the service | Rejected |
| Installing a third-party repository package instead of generating this | Rejected |

## References

- [`unit-of-work-standards.md`](unit-of-work-standards.md) — saving and transactions.
- [`ef-core-standards.md`](ef-core-standards.md) — query, tracking, and migration rules the repository must follow.
