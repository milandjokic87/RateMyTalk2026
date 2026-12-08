---
description: FluentValidation via endpoint filter + Minimal API model binding.
---

# Validation and model binding

Validation runs in an **endpoint filter** — one generic filter that resolves the request's `IValidator<T>` from DI and short-circuits with a `ValidationProblemDetails` if validation fails. This keeps handlers focused on the happy path.

## Endpoint filter

```csharp
public class ValidationFilter<T> : IEndpointFilter where T : class
{
    private readonly IValidator<T> _validator;

    public ValidationFilter(IValidator<T> validator) => _validator = validator;

    public async ValueTask<object?> InvokeAsync(
        EndpointFilterInvocationContext context, EndpointFilterDelegate next)
    {
        var argument = context.Arguments.OfType<T>().FirstOrDefault();
        if (argument is null)
            return Results.Problem("Invalid request", statusCode: 400);

        var result = await _validator.ValidateAsync(argument, context.HttpContext.RequestAborted);
        if (!result.IsValid)
        {
            var errors = result.Errors
                .GroupBy(e => e.PropertyName)
                .ToDictionary(g => g.Key, g => g.Select(e => e.ErrorMessage).ToArray());
            return Results.ValidationProblem(errors);
        }

        return await next(context);
    }
}
```

Attach to endpoints that accept a validated request body:

```csharp
group.MapPost("/", CreateAsync)
    .AddEndpointFilter<ValidationFilter<CreateUserRequest>>();

group.MapPatch("/{id:guid}", UpdateAsync)
    .AddEndpointFilter<ValidationFilter<UpdateUserRequest>>();
```

## Validator location

Feature-folder layout keeps the validator next to its DTO:

```
Features/Users/
├── CreateUserRequest.cs
└── CreateUserRequestValidator.cs
```

Register validators once at startup:

```csharp
builder.Services.AddValidatorsFromAssemblyContaining<Program>();
```

## Model binding rules

- Route parameters have type constraints (`{id:guid}`, `{page:int:min(1)}`). Malformed input is rejected before the handler runs.
- Complex query objects use a `record` + `[AsParameters]`.
- Body binding is JSON by default; the serializer options come from `ConfigureHttpJsonOptions` if you need to customize (e.g. camelCase, enum-as-string).

```csharp
builder.Services.ConfigureHttpJsonOptions(o =>
{
    o.SerializerOptions.PropertyNamingPolicy = JsonNamingPolicy.CamelCase;
    o.SerializerOptions.Converters.Add(new JsonStringEnumConverter());
});
```

## Response for validation errors

`Results.ValidationProblem(errors)` produces a `ValidationProblemDetails` shape; ASP.NET Core sets `type` to an RFC 9110 section URI at runtime:

```json
{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.1",
  "title": "One or more validation errors occurred.",
  "status": 400,
  "errors": {
    "Email": ["Email is required", "Invalid email format"],
    "Password": ["Password must be at least 12 characters"]
  }
}
```

Declare it on the endpoint:

```csharp
group.MapPost("/", CreateAsync)
    .AddEndpointFilter<ValidationFilter<CreateUserRequest>>()
    .ProducesValidationProblem();
```

## Do not double-validate

- The endpoint filter is authoritative. Do not repeat validation in the service.
- The service may still enforce *business* invariants (uniqueness, cross-field rules that depend on DB state) and throw domain exceptions — those aren't validation failures, they're 409 / 400 conditions.

## Common validator rules

| Field type | Rules |
|-----------|-------|
| Email | `NotEmpty`, `EmailAddress`, `MaximumLength(256)` |
| Password | `NotEmpty`, `MinimumLength(12)`, uppercase / lowercase / digit |
| Name | `NotEmpty`, `MaximumLength(200)` |
| Guid id | `NotEmpty` |
| Enum string | `IsInEnum()` or `Must(...)` |
| Pagination | `GreaterThan(0)` (page), `InclusiveBetween(1, 100)` (limit) |
