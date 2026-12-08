---
description: Organizing Minimal API endpoints — extension methods, feature folders, project layout.
---

# Endpoint organization

## File layout

Feature-oriented layout keeps everything about one resource together:

```
src/Api/
├── Program.cs
├── GlobalExceptionHandler.cs
├── Filters/
│   └── ValidationFilter.cs
├── Features/
│   ├── Users/
│   │   ├── UserEndpoints.cs        # MapUserEndpoints + handlers
│   │   ├── CreateUserRequest.cs    # record DTOs
│   │   ├── UserDto.cs
│   │   ├── UserMapping.cs          # ToDto extension methods
│   │   ├── IUserService.cs
│   │   ├── UserService.cs
│   │   └── CreateUserRequestValidator.cs
│   └── Auth/
│       ├── AuthEndpoints.cs
│       ├── LoginRequest.cs
│       ├── TokenService.cs
│       └── ...
└── Data/
    ├── AppDbContext.cs
    └── Migrations/
```

Small services can keep this in a single project. Once the service grows past a handful of features, split into `Api` (endpoints, DI, middleware) and `Application` (services, DTOs, validators, mapping) — but a Clean-Arch four-layer split is out of scope for this style.

## Extension method per resource

Each feature exposes one extension method that maps its endpoints. `Program.cs` calls them.

```csharp
// Features/Users/UserEndpoints.cs
public static class UserEndpoints
{
    public static IEndpointRouteBuilder MapUserEndpoints(this IEndpointRouteBuilder app)
    {
        var group = app.MapGroup("/api/users")
            .WithTags("Users")
            .RequireAuthorization();

        group.MapGet("/{id:guid}", GetByIdAsync)
            .Produces<UserDto>()
            .ProducesProblem(StatusCodes.Status404NotFound);

        // ... other verbs

        return app;
    }

    private static async Task<Ok<UserDto>> GetByIdAsync(
        Guid id, IUserService users, CancellationToken ct)
    {
        var user = await users.GetByIdAsync(id, ct);
        return TypedResults.Ok(user);
    }
}
```

## Handler style choices

Two acceptable patterns:

1. **Inline lambdas** — fine when the handler is a single line calling a service.
2. **Named private static methods** — preferred when the handler has more than one statement or benefits from a self-describing name. Named methods are also easier to unit-test in isolation.

Do not mix within one file — pick one style per endpoint group.

## Naming

- Extension method: `Map{Resource}Endpoints`.
- Endpoint methods: verb-based (`GetByIdAsync`, `CreateAsync`, `UpdateAsync`, `DeleteAsync`, `ListAsync`).
- One `record` per DTO, files named for the record (`CreateUserRequest.cs`).

## DTO mapping

Name the mapping file `{Resource}Mapping.cs` (e.g. `UserMapping.cs`) and place it in the feature folder alongside the DTO and endpoint files. Expose mapping as extension methods (`entity.ToDto()`). The full convention — record-only DTOs, one method per direction, what fields to exclude — is documented in [`dto-mapping.md`](../../dotnet-clean-architecture-engineering/reference/dto-mapping.md); the only difference for the Minimal API style is the file location (`Features/{Resource}/` rather than `Application/Mapping/`).

## Do NOT create controllers

Attribute-routed controllers (`[ApiController]`, `[Route]`) belong to the Clean Architecture style skill. Mixing both in one project creates two sources of truth for routing.

## Cross-cutting metadata

Apply once at the group level, not per endpoint:

```csharp
var admin = app.MapGroup("/api/admin")
    .WithTags("Admin")
    .RequireAuthorization("Admin")
    .WithOpenApi(op => { op.Description = "Admin-only endpoints"; return op; });
```

Endpoint-level metadata (`Produces`, `Accepts`, `AllowAnonymous`) then only lists the *deltas* from the group.

## Testing endpoints

- Named private static methods can be called directly from unit tests once the service dependency is mockable.
- Prefer integration tests via `WebApplicationFactory<Program>` for full-stack coverage — see [integration-test-standards](../../dotnet-engineering/reference/integration-test-standards.md). Note the `public partial class Program { }` line in `Program.cs` is required for `WebApplicationFactory<Program>` to find the entry point.
