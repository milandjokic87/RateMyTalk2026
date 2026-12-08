---
description: .NET / ASP.NET Core security standards — input validation, injection, auth, secrets, data protection.
---

# Security standards (.NET / ASP.NET Core)

Style-agnostic security rules. Where the enforcement point differs by style (endpoint filter vs `[Authorize]` attribute, ProblemDetails middleware vs exception filter), the *rule* stays the same and the *mechanism* is defined in the chosen style skill.

## Input validation

- Every request DTO has an associated validator (FluentValidation is the committed library).
- Validate at the boundary — do not push string-parsing into service methods.
- Whitelist accepted fields; never map a request DTO onto an entity if it means unwanted fields could be updated.
- Route parameters use type constraints (`{id:guid}`, `{id:int}`) so malformed input is rejected before reaching the handler.

```csharp
public class CreateUserRequestValidator : AbstractValidator<CreateUserRequest>
{
    public CreateUserRequestValidator()
    {
        RuleFor(x => x.Email)
            .NotEmpty()
            .EmailAddress()
            .MaximumLength(256);

        RuleFor(x => x.Password)
            .NotEmpty()
            .MinimumLength(12)
            .Matches("[A-Z]").WithMessage("Must contain uppercase")
            .Matches("[a-z]").WithMessage("Must contain lowercase")
            .Matches("[0-9]").WithMessage("Must contain a digit");

        RuleFor(x => x.Name).NotEmpty().MaximumLength(200);
    }
}
```

## SQL and query injection

- LINQ against EF Core is parameterized — safe by construction.
- Raw SQL: only via `ExecuteSqlInterpolatedAsync` / `FromSqlInterpolated`. Never `ExecuteSqlRawAsync` with string concatenation.
- Do not build LINQ predicates from unsanitized user strings via `System.Linq.Dynamic`.

## Passwords

- Hash with **BCrypt** (`BCrypt.Net-Next`) with `workFactor: 12` minimum.
- Never store, log, or return password hashes across service boundaries.

```csharp
var hash = BCrypt.Net.BCrypt.HashPassword(password, workFactor: 12);
var isValid = BCrypt.Net.BCrypt.Verify(password, storedHash);
```

## JWT (when using bearer auth)

- Key comes from configuration (`Jwt:Key`). Missing key fails startup.
- Token **must** have an explicit `expires`. Recommend ≤ 7 days for user sessions; shorter for privileged operations.
- Payload contains only `sub` (userId), `role`, `jti`, `exp`, `iss`, `aud`. Never include email, PII, or credentials.
- Validate `Issuer`, `Audience`, `Lifetime`, `IssuerSigningKey`. Set `ClockSkew = TimeSpan.Zero` to avoid silent grace periods.

## Generic auth errors

Never leak *which* credential was wrong.

```csharp
// Correct — same message for "no such user" and "wrong password"
throw new UnauthorizedException("Invalid credentials");
```

## Authorization

- Every non-public endpoint is authenticated. Style skills define the mechanism (`[Authorize]` attribute or `.RequireAuthorization()`).
- Public endpoints are explicitly marked (`[AllowAnonymous]` / `.AllowAnonymous()`).
- Resource ownership (IDOR prevention) is checked in the service, not the endpoint:

```csharp
var project = await _repository.FirstOrDefaultAsync(p => p.Id == projectId, ct)
    ?? throw new NotFoundException("Project", projectId);

if (project.OwnerId != userId)
    throw new ForbiddenException("You do not have access to this project");
```

## Data protection

- Never return entities directly. Always project to a DTO — this eliminates the accidental exposure of `PasswordHash`, `DeletedAt`, internal FKs, etc.
- Do not log request bodies, tokens, or user PII (including email addresses). Log only opaque identifiers (`{UserId}`) with structured placeholders.
- 500 responses must not include stack traces or exception details in production.

```csharp
_logger.LogInformation("User created: {UserId}", user.Id);
_logger.LogWarning("Failed login attempt");
```

## Secrets management

- No hardcoded secrets. Ever.
- Local dev: `dotnet user-secrets`.
- Environments: environment variables or a secrets service (Azure Key Vault / AWS Secrets Manager / Parameter Store).
- Validate that all required configuration keys are present at startup — fail fast rather than at first request.

```csharp
var requiredKeys = new[] { "Jwt:Key", "Jwt:Issuer", "Jwt:Audience", "ConnectionStrings:Default" };
foreach (var key in requiredKeys)
{
    if (string.IsNullOrEmpty(builder.Configuration[key]))
        throw new InvalidOperationException($"Missing required configuration: {key}");
}
```

## Transport and CORS

- `app.UseHttpsRedirection()` for anything not fronted by a load balancer that terminates TLS *and* enforces HTTPS itself.
- CORS: allowlist origins from configuration. Never `.AllowAnyOrigin()` in production.

```csharp
builder.Services.AddCors(o => o.AddDefaultPolicy(p =>
    p.WithOrigins(builder.Configuration.GetSection("Cors:AllowedOrigins").Get<string[]>()!)
     .AllowAnyMethod()
     .AllowAnyHeader()
     .AllowCredentials()));
```

## Rate limiting and DoS protection

- Use ASP.NET Core's built-in rate limiter (`AddRateLimiter`) at the endpoint or route group level for auth endpoints and any endpoint that hits an expensive downstream.
- Log rate-limit rejections at `Warning`.

## Dependency and supply chain

- Renovate or Dependabot on the repo.
- `dotnet list package --vulnerable` in CI; fail the pipeline on known critical vulnerabilities.
- Avoid pre-release / RC packages in main branches unless there's a written reason.

## Zero-tolerance violations

| Violation | Consequence |
|-----------|-------------|
| Endpoint without validator | Rejected |
| Raw SQL with string concatenation | Rejected |
| Hardcoded secret or connection string | Rejected |
| BCrypt work factor < 12 | Rejected |
| Specific "user not found" / "wrong password" errors | Rejected |
| Entity returned directly from API | Rejected |
| Sensitive data in logs | Rejected |
| Stack trace in API error response | Rejected |
| Open CORS (`AllowAnyOrigin`) in production | Rejected |
| Missing authorization on protected endpoint | Rejected |
| JWT without expiration | Rejected |

## Enforcement checklist

- [ ] All request DTOs have validators
- [ ] Route parameters use type constraints (`{id:guid}`)
- [ ] BCrypt with work factor ≥ 12
- [ ] JWT key from configuration, `Issuer`/`Audience`/`Lifetime` validated, `ClockSkew = 0`
- [ ] Generic auth error messages
- [ ] DTOs for all API responses; no entity exposure
- [ ] No sensitive data in logs
- [ ] HTTPS enforced (redirect or infra)
- [ ] CORS restricted to allowlist
- [ ] Required configuration validated at startup
- [ ] `appsettings.Development.json` in `.gitignore`
