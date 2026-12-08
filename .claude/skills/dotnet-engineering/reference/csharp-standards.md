---
description: C# 12 / .NET 8 language rules — nullability, records, async, pattern matching. Style-agnostic.
---

# C# language standards (.NET 8 LTS)

Language-only rules. Nothing in this file touches ASP.NET Core routing, controllers, or endpoint layout — those live in the chosen style skill.

## Compiler configuration (mandatory)

```xml
<!-- Directory.Build.props or .csproj -->
<PropertyGroup>
    <TargetFramework>net8.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
    <TreatWarningsAsErrors>true</TreatWarningsAsErrors>
    <EnforceCodeStyleInBuild>true</EnforceCodeStyleInBuild>
    <AnalysisLevel>latest-recommended</AnalysisLevel>
</PropertyGroup>
```

- Enable nullable reference types repo-wide.
- Treat warnings as errors — analyzer output must not become noise.
- `.NET 9 delta:` bumping `<TargetFramework>` to `net9.0` is a runtime-only change; language rules below apply unchanged.

## Nullable reference types

- Never suppress a null warning with `!` unless the variable has already been null-checked.
- Prefer explicit `T?` return types for methods that can legitimately return null.
- At the service boundary, guard with `?? throw` — never propagate `null` past the service layer.

```csharp
var user = await _repository.FirstOrDefaultAsync(u => u.Id == id, ct)
    ?? throw new NotFoundException("User", id);
```

## No `object` / `dynamic` in public APIs

Public method signatures, DTOs, and service interfaces must use concrete types. `dynamic` and `object` are permitted only for framework-adjacent glue where no better type exists (rare).

## Records for DTOs and value objects

- All request/response DTOs are `record` types.
- Simple positional records for flat requests; `record` with `required` / `init` properties for complex or partial-update requests.
- Never expose EF Core entities directly; project to DTOs at the service boundary.

```csharp
public record CreateUserRequest(string Email, string Password, string Name);

public record UpdateUserRequest(string? Name, string? Email);

public record UserDto(Guid Id, string Email, string Name, string Role, DateTime CreatedAt);

public record PagedResult<T>
{
    public required IReadOnlyList<T> Items { get; init; }
    public required int TotalCount { get; init; }
    public required int Page { get; init; }
    public required int Limit { get; init; }
    public required bool HasMore { get; init; }
}
```

## Explicit access modifiers

Every type and member has an explicit `public` / `internal` / `private` / `protected` modifier. Do not rely on defaults.

## Naming conventions

| Element | Convention | Example |
|---------|-----------|---------|
| Class | PascalCase | `UserService` |
| Interface | `I` + PascalCase | `IUserService` |
| Method | PascalCase | `GetByIdAsync` |
| Property | PascalCase | `CreatedAt` |
| Private field | `_camelCase` | `_repository`, `_logger` |
| Parameter | camelCase | `userId`, `cancellationToken` |
| Local variable | camelCase | `existingUser` |
| Constant | PascalCase | `MaxRetryCount` |
| Enum value | PascalCase | `TaskPriority.High` |

Async methods must have the `Async` suffix.

## Async / await

- All I/O is async. No `Task.Result`, no `.GetAwaiter().GetResult()`, no `.Wait()`.
- Every public async method accepts a `CancellationToken` (default `default`).
- Library / shared-project code uses `ConfigureAwait(false)` on awaits.
- ASP.NET Core application code (controllers, endpoint handlers, services) does not need `ConfigureAwait`.

```csharp
public async Task<UserDto> GetByIdAsync(Guid id, CancellationToken ct = default)
{
    var user = await _repository.FirstOrDefaultAsync(u => u.Id == id, ct);
    return user is null ? throw new NotFoundException("User", id) : user.ToDto();
}
```

## Pattern matching and switch expressions

Prefer switch expressions and property patterns over long `if / else` ladders. Use `is null` / `is not null` rather than `== null`.

```csharp
var statusCode = exception switch
{
    NotFoundException => 404,
    ConflictException => 409,
    ForbiddenException => 403,
    _ => 500
};

if (user is { Role: "admin" })
{
    // admin-specific logic
}
```

## Collection expressions and primary constructors (C# 12)

- Use collection expressions `[]` for initializers where inference is clean.
- Primary constructors are permitted for services with only DI-injected dependencies; fall back to a classic constructor when readability benefits from explicit `_field` naming.

```csharp
public class UserService(IUserRepository repository, ILogger<UserService> logger) : IUserService
{
    public async Task<UserDto> GetByIdAsync(Guid id, CancellationToken ct)
    {
        var user = await repository.FirstOrDefaultAsync(u => u.Id == id, ct)
            ?? throw new NotFoundException("User", id);
        logger.LogInformation("User fetched: {UserId}", id);
        return user.ToDto();
    }
}
```

## Namespaces and using directives

- File-scoped namespaces (`namespace MyApp.Application.Services;`).
- Put shared framework usings in a `GlobalUsings.cs`; keep per-file usings for local dependencies.

## Exceptions

- Exceptions represent exceptional conditions. Do not use them for control flow.
- Never swallow. Every `catch` either handles the case or logs and rethrows.
- Wrap technical exceptions into a domain-specific exception at the boundary where they become meaningful.
- Domain exception hierarchy (name / status code / meaning) is owned by the chosen style skill; this file requires only that domain exceptions exist and are thrown from services.

```csharp
try
{
    await _unitOfWork.SaveChangesAsync(ct);
}
catch (DbUpdateConcurrencyException)
{
    throw new ConflictException("Record modified by another user");
}
catch (DbUpdateException ex) when (ex.InnerException is SqlException { Number: 2601 or 2627 })
{
    throw new ConflictException("Duplicate key");
}
```

## Immutability, collections, and LINQ

- Prefer `IReadOnlyList<T>` / `IReadOnlyCollection<T>` in public APIs; use `List<T>` internally.
- Never return an internal mutable collection directly to a caller you don't trust to leave it alone.
- Avoid side effects inside `Select`, `Where`, etc.
- Prefer a `foreach` when a LINQ chain hurts readability.
- Do not use parallel LINQ unless explicitly justified.

## Logging

- Use `ILogger<T>` and message templates with named placeholders — never string interpolation into the message.
- Include context (user id, request id) via structured properties, not string concatenation.
- Never log secrets, tokens, passwords, or full request/response bodies containing PII.

```csharp
_logger.LogInformation("User created: {UserId}", user.Id);
_logger.LogWarning("Duplicate email attempt");
_logger.LogError(ex, "Failed to create user");
```

## Testability

- Depend on interfaces at seams that need testing; concrete types elsewhere.
- No static state in business logic. Utility statics are permitted only if pure.
- Prefer records / small value types for parameters over long positional lists.

## Zero-tolerance violations

| Violation | Consequence |
|-----------|-------------|
| `object` / `dynamic` in public API surface | Rejected |
| `!` null suppression without a null check | Rejected |
| `Task.Result` / `.GetAwaiter().GetResult()` / `.Wait()` | Rejected |
| Missing `CancellationToken` on async method | Rejected |
| Missing `Async` suffix on async method | Rejected |
| Raw `throw new Exception(...)` | Rejected |
| Empty `catch` block | Rejected |
| Mutable `class` DTO (must be `record`) | Rejected |
| Missing explicit access modifier | Rejected |
| `Console.WriteLine` in production code | Rejected |

## Enforcement

- Build with `TreatWarningsAsErrors=true` and nullable enabled.
- Analyzer: `Microsoft.CodeAnalysis.NetAnalyzers` at `latest-recommended`.
- Code review: nullability, async patterns, record DTOs, logging placeholders.
