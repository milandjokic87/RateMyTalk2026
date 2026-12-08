---
description: Minimal API standards — Program.cs shape, route groups, typed results, DI, OpenAPI.
---

# Minimal API standards

## Program.cs shape

`Program.cs` wires up the app and delegates endpoint mapping to per-feature extension methods (see [endpoint-organization](endpoint-organization.md)).

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();
builder.Services.AddProblemDetails();
builder.Services.AddValidatorsFromAssemblyContaining<Program>();

builder.Services.AddDbContext<AppDbContext>(options =>
    options.UseSqlServer(builder.Configuration.GetConnectionString("Default")));

builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer();  // full token-validation options — see authentication.md

builder.Services.AddAuthorization(options =>
{
    options.AddPolicy("Admin", policy => policy.RequireRole("admin"));
});

builder.Services.AddScoped<IUserService, UserService>();
builder.Services.AddExceptionHandler<GlobalExceptionHandler>();

var app = builder.Build();

app.UseHttpsRedirection();
app.UseAuthentication();
app.UseAuthorization();
app.UseExceptionHandler();

if (app.Environment.IsDevelopment())
{
    app.UseSwagger();
    app.UseSwaggerUI();
}

app.MapUserEndpoints();
app.MapAuthEndpoints();

app.Run();

public partial class Program { }
```

## Route groups

Group endpoints by resource. Apply cross-cutting metadata (auth, tags, common ProducesResponseType) at the group level.

```csharp
public static class UserEndpoints
{
    public static IEndpointRouteBuilder MapUserEndpoints(this IEndpointRouteBuilder app)
    {
        var group = app.MapGroup("/api/users")
            .WithTags("Users")
            .RequireAuthorization()
            .WithOpenApi();

        group.MapGet("/", GetAllAsync)
            .Produces<PagedResult<UserDto>>(StatusCodes.Status200OK);

        group.MapGet("/{id:guid}", GetByIdAsync)
            .Produces<UserDto>(StatusCodes.Status200OK)
            .ProducesProblem(StatusCodes.Status404NotFound);

        group.MapPost("/", CreateAsync)
            .AllowAnonymous()
            .AddEndpointFilter<ValidationFilter<CreateUserRequest>>()
            .Produces<UserDto>(StatusCodes.Status201Created)
            .ProducesValidationProblem()
            .ProducesProblem(StatusCodes.Status409Conflict);

        group.MapPatch("/{id:guid}", UpdateAsync)
            .AddEndpointFilter<ValidationFilter<UpdateUserRequest>>()
            .Produces<UserDto>(StatusCodes.Status200OK)
            .ProducesValidationProblem()
            .ProducesProblem(StatusCodes.Status404NotFound);

        group.MapDelete("/{id:guid}", DeleteAsync)
            .RequireAuthorization("Admin")
            .Produces(StatusCodes.Status204NoContent)
            .ProducesProblem(StatusCodes.Status404NotFound);

        return app;
    }

    // handler methods below — see endpoint-organization.md
}
```

## Endpoint handlers stay thin

Handlers accept parameters (from route / query / body) and injected services. They call the service and return a typed `Results.*`.

```csharp
private static async Task<Ok<UserDto>> GetByIdAsync(
    Guid id, IUserService users, CancellationToken ct)
{
    var user = await users.GetByIdAsync(id, ct);
    return TypedResults.Ok(user);
}

private static async Task<Created<UserDto>> CreateAsync(
    CreateUserRequest request, IUserService users, CancellationToken ct)
{
    var user = await users.CreateAsync(request, ct);
    return TypedResults.Created($"/api/users/{user.Id}", user);
}

private static async Task<NoContent> DeleteAsync(
    Guid id, IUserService users, CancellationToken ct)
{
    await users.DeleteAsync(id, ct);
    return TypedResults.NoContent();
}
```

## Typed results and OpenAPI

- Return `TypedResults.*` rather than bare `Results.*`. Use a concrete return type (`Ok<T>`, `Created<T>`, `NoContent`) when the handler has a single success outcome; use `Results<T1, T2, ...>` when the handler itself returns multiple typed outcomes. Outcomes produced by the global exception handler (404, 500) are documented with `.ProducesProblem(...)` at the registration call site — they do not need to appear in the handler's return type.
- Declare status codes with `.Produces<T>(...)`, `.ProducesProblem(...)`, `.ProducesValidationProblem()`. Every status the endpoint can return must be declared, even the ones the exception handler produces (401, 500).

## Model binding

- Route parameters use type constraints: `{id:guid}`, `{page:int}`.
- `[FromRoute]` / `[FromQuery]` / `[FromBody]` are inferred from position and type; annotate explicitly only when the inference is wrong.
- Complex query objects use `[AsParameters]` and a `record` parameter object.

```csharp
public record UserListQuery([FromQuery] int Page = 1, [FromQuery] int Limit = 20);

group.MapGet("/", async ([AsParameters] UserListQuery q, IUserService users, CancellationToken ct) =>
    TypedResults.Ok(await users.GetAllAsync(q.Page, q.Limit, ct)));
```

## Dependency injection

- Register services with the standard `AddScoped` / `AddTransient` / `AddSingleton`.
- Handler parameters are resolved from DI when the parameter is not bound from route / query / body / header.
- Endpoints do not receive `DbContext` — they receive service interfaces (`IUserService`).

## Zero-tolerance violations

| Violation | Consequence |
|-----------|-------------|
| Endpoint containing business logic beyond input parsing | Rejected |
| Endpoint accessing `DbContext` directly | Rejected |
| Route parameter without type constraint (`{id}` vs `{id:guid}`) | Rejected |
| Missing `.Produces` / `.ProducesProblem` metadata | Rejected |
| Untyped `Results.Ok(...)` when `TypedResults.Ok<T>(...)` is possible | Rejected |
| Per-endpoint try/catch for domain exceptions | Rejected (handle in middleware) |
