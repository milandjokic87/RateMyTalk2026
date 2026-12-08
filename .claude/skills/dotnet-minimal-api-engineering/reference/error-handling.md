---
description: Global exception handling middleware + ProblemDetails for Minimal API.
---

# Error handling (Minimal API)

Errors flow through a single global handler — `IExceptionHandler` registered in the pipeline — that maps exceptions to ProblemDetails. Endpoints and services throw domain exceptions; nothing catches them locally.

## Domain exception hierarchy

Owned by the application (not the framework). Same set works for either style skill:

```csharp
public abstract class DomainException : Exception
{
    public int StatusCode { get; }
    protected DomainException(string message, int statusCode) : base(message) => StatusCode = statusCode;
}

public class NotFoundException(string entity, object id)
    : DomainException($"{entity} with id {id} was not found", 404);

public class ConflictException(string message) : DomainException(message, 409);
public class ForbiddenException(string message) : DomainException(message, 403);
public class UnauthorizedException(string message) : DomainException(message, 401);
public class BadRequestException(string message) : DomainException(message, 400);
```

Place these in a `Common/Exceptions/` folder (single-project) or `Application/Common/Exceptions/` (two-project) — this style skill deliberately does not mandate a `Domain` project.

## Global exception handler (`IExceptionHandler`)

```csharp
public class GlobalExceptionHandler : IExceptionHandler
{
    private readonly ILogger<GlobalExceptionHandler> _logger;
    private readonly IHostEnvironment _environment;

    public GlobalExceptionHandler(
        ILogger<GlobalExceptionHandler> logger, IHostEnvironment environment)
    {
        _logger = logger;
        _environment = environment;
    }

    public async ValueTask<bool> TryHandleAsync(
        HttpContext context, Exception exception, CancellationToken ct)
    {
        var (statusCode, title) = exception switch
        {
            NotFoundException => (404, "Not Found"),
            ConflictException => (409, "Conflict"),
            ForbiddenException => (403, "Forbidden"),
            UnauthorizedException => (401, "Unauthorized"),
            BadRequestException => (400, "Bad Request"),
            FluentValidation.ValidationException => (400, "One or more validation errors occurred."),
            _ => (500, "Internal Server Error")
        };

        var type = statusCode switch
        {
            400 => "https://tools.ietf.org/html/rfc9110#section-15.5.1",
            401 => "https://tools.ietf.org/html/rfc9110#section-15.5.2",
            403 => "https://tools.ietf.org/html/rfc9110#section-15.5.4",
            404 => "https://tools.ietf.org/html/rfc9110#section-15.5.5",
            409 => "https://tools.ietf.org/html/rfc9110#section-15.5.10",
            _   => "https://tools.ietf.org/html/rfc9110#section-15.6.1"
        };

        if (statusCode >= 500)
            _logger.LogError(exception, "Unhandled exception: {Message}", exception.Message);

        var problem = new ProblemDetails
        {
            Type = type,
            Status = statusCode,
            Title = title,
            Detail = statusCode < 500 ? exception.Message : "An unexpected error occurred",
            Instance = context.Request.Path
        };

        if (_environment.IsDevelopment() && statusCode >= 500)
            problem.Extensions["stackTrace"] = exception.StackTrace;

        context.Response.StatusCode = statusCode;
        context.Response.ContentType = "application/problem+json";
        await context.Response.WriteAsJsonAsync(problem, ct);
        return true;
    }
}
```

Registration in `Program.cs`:

```csharp
builder.Services.AddProblemDetails();
builder.Services.AddExceptionHandler<GlobalExceptionHandler>();

// ...

app.UseExceptionHandler();
```

## Rules

- Endpoints and services **never** catch a domain exception. Let it propagate.
- Validation errors (`ValidationException` from FluentValidation, or the endpoint filter's `ValidationProblem` result) short-circuit before the handler runs — no additional handling needed.
- Never expose stack traces in production. The `IsDevelopment()` check above is the only exception.
- Never expose exception messages for 500-class errors. The handler collapses them to `"An unexpected error occurred"`.

## Alternative: exception middleware

If you prefer explicit middleware over `IExceptionHandler`, use `app.UseExceptionHandler(errorApp => errorApp.Run(async context => { ... }))`. Both are equivalent; pick one and stay consistent.

## Zero-tolerance violations

| Violation | Consequence |
|-----------|-------------|
| Per-endpoint try/catch for domain exceptions | Rejected |
| Raw `Exception` thrown from a service | Rejected — throw a `DomainException` subtype |
| Stack trace exposed in a production 500 response | Rejected |
| 500 response leaking `exception.Message` | Rejected |
| Multiple exception handlers with overlapping responsibilities | Rejected |
