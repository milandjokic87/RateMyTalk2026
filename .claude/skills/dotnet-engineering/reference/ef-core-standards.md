---
description: EF Core 8 standards — DbContext lifetime, migrations, LINQ query patterns, concurrency, and tracking.
---

# EF Core standards (EF Core 8)

## When to apply

Any change that touches an entity, `DbContext`, migration, or query.

## DbContext lifetime and registration

- Register `DbContext` as **scoped** (the default of `AddDbContext`) so one instance per HTTP request.
- Never store a `DbContext` in a static, singleton, or captured closure that outlives the scope.

```csharp
builder.Services.AddDbContext<AppDbContext>(options =>
    options.UseSqlServer(builder.Configuration.GetConnectionString("Default")));
```

For background services that need the full `IUnitOfWork` + `IRepository` stack (all three are scoped and must share one `AppDbContext` instance), inject `IServiceScopeFactory` and create a scope per iteration — this is the pattern used by the outbox dispatcher. For lightweight background work that accesses EF Core directly without those abstractions, prefer `IDbContextFactory<T>` and dispose contexts per unit of work. See [repository-standards](./repository-standards.md) and [unit-of-work-standards](./unit-of-work-standards.md).

## Entity design

- Entities live in the domain layer (or the single-project equivalent). Keep them clear of API annotations.
- Use `Guid` primary keys unless there's a compelling reason otherwise.
- Include `CreatedAt`, `UpdatedAt`, and (where applicable) `DeletedAt` timestamps for auditing.
- Model soft-delete via a `DeletedAt` column and a global query filter — do not physically delete rows.

```csharp
public class User
{
    public Guid Id { get; set; }
    public required string Email { get; set; }
    public required string PasswordHash { get; set; }
    public required string Name { get; set; }
    public string Role { get; set; } = "user";
    public DateTime CreatedAt { get; set; }
    public DateTime? UpdatedAt { get; set; }
    public DateTime? DeletedAt { get; set; }
}
```

Entity type configuration (column mapping, indexes, constraints, relationships, concurrency tokens, owned/complex types) is documented in [`ef-core-entity-configuration.md`](ef-core-entity-configuration.md).

## Query patterns

- Use LINQ; never build SQL by string concatenation.
- Read-only queries: chain `.AsNoTracking()` so EF Core does not track entities it will not save.
- Project to DTOs with `.Select(...)` in the query when possible — avoids materializing full entities and never accidentally exposes sensitive columns.
- Use `.FirstOrDefaultAsync(ct)` for optional lookups; `SingleOrDefaultAsync` only when duplicates would indicate a bug.
- Always pass `CancellationToken` into async EF calls.

```csharp
var dto = await _context.Users
    .AsNoTracking()
    .Where(u => u.Id == id)
    .Select(u => new UserDto(u.Id, u.Email, u.Name, u.Role, u.CreatedAt))
    .FirstOrDefaultAsync(ct);
```

## Pagination

Standard pattern for paginated lists — order by a stable column, then `Skip`/`Take`.

```csharp
var query = _context.Users.AsNoTracking().OrderBy(u => u.CreatedAt);
var totalCount = await query.CountAsync(ct);
var items = await query
    .Skip((page - 1) * limit)
    .Take(limit)
    .Select(u => new UserDto(u.Id, u.Email, u.Name, u.Role, u.CreatedAt))
    .ToListAsync(ct);
```

For high-volume APIs, prefer keyset pagination (a `WHERE Id > lastSeenId`) over `Skip`.

## Raw SQL

- Only use raw SQL when LINQ cannot express the query.
- Parameterize using `ExecuteSqlInterpolatedAsync` / `FromSqlInterpolated` — never `ExecuteSqlRawAsync` with string concatenation.

```csharp
await _context.Database.ExecuteSqlInterpolatedAsync(
    $"UPDATE Users SET Role = {role} WHERE Id = {id}", ct);
```

## Migrations

- One migration per logical change; small and reviewable.
- Migration names use a verb + object (`AddUserRoles`, `RenameProjectStatusColumn`).
- Never edit an already-applied migration; add a new one.
- Do not check in migrations that require destructive DDL without a plan (backfill script, deployment note).

```bash
dotnet ef migrations add AddUserRoles --project src/Infrastructure --startup-project src/Api
dotnet ef database update --project src/Infrastructure --startup-project src/Api
```

## Concurrency

- For entities that can be updated by multiple actors, use a `rowversion` column and check `DbUpdateConcurrencyException` at the service boundary.
- Translate concurrency exceptions to a domain `ConflictException` (409) rather than leaking EF Core types out of the data layer.
- Configure the token fluently with `IsRowVersion()` (or `IsConcurrencyToken()` for a column-based token) — see [`ef-core-entity-configuration.md`](ef-core-entity-configuration.md) §11. Do not use the `[Timestamp]` annotation; entities stay annotation-free.

```csharp
public class Project
{
    public Guid Id { get; set; }
    public byte[]? RowVersion { get; set; }
}

// ProjectConfiguration : IEntityTypeConfiguration<Project>
builder.Property(p => p.RowVersion).IsRowVersion();
```

## Transactions

- A single `SaveChangesAsync` call is an implicit transaction — sufficient for most write paths.
- Multi-aggregate writes wrap in an explicit `IDbContextTransaction` — generate a Unit of Work to own this; see [`unit-of-work-standards.md`](unit-of-work-standards.md).
- For cross-service consistency (write to DB + publish event), use the outbox pattern — see [dotnet-microservice-patterns / messaging-and-outbox](../../dotnet-microservice-patterns/reference/messaging-and-outbox.md).

## Global query filters

- Soft-delete filter is defined once in `OnModelCreating` per entity and always applied.
- Use `.IgnoreQueryFilters()` deliberately (admin/audit views).

```csharp
modelBuilder.Entity<User>().HasQueryFilter(u => u.DeletedAt == null);
```

## Zero-tolerance violations

| Violation | Consequence |
|-----------|-------------|
| String-concatenated raw SQL | Rejected |
| DbContext captured as singleton / static | Rejected |
| Tracking query for read-only path | Rejected in review |
| Physical `Remove` when soft-delete is standard | Rejected |
| Editing an applied migration | Rejected |
| Exposing entity types across the service boundary | Rejected |

## References

- Repository and Unit of Work conventions (generated, package-free) live in [`repository-standards.md`](repository-standards.md) and [`unit-of-work-standards.md`](unit-of-work-standards.md).
- [`security-standards.md`](security-standards.md) — data protection and PII rules that also apply to EF projections.
