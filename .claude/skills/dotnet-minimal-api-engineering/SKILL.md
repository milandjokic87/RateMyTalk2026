---
id: dotnet-minimal-api-engineering
name: .NET Minimal API Engineering
activity: build
description: ASP.NET Core Minimal API engineering standards — endpoint routing, route groups, endpoint filters, model binding, and error middleware. Peer of dotnet-clean-architecture-engineering (choose one per project). Pairs with dotnet-engineering for language, EF Core, testing, and security. Use when building services with WebApplication.MapGet / MapPost endpoints instead of attribute-routed controllers.
role: developer
context: [standards, api-patterns, validation]
tags: [dotnet, minimal-api, aspnet-core, backend]
next: [dotnet-microservice-patterns]
source: starter-kit
imported: 2026-09-17
stage: early
upstream_version: ""
upstream_path: stages/1-early-stage/software-development/back-end/dotnet/skills/dotnet-minimal-api-engineering
---

<!-- Tool: Claude Code -->
<!-- Interactive mode: When this skill presents numbered options (e.g., "1. ...", "2. ..."),
     use the AskUserQuestion tool with those options as predefined choices.
     This lets the user click to select instead of typing.
     Always wait for the user's selection before proceeding to the next step. -->

# .NET Minimal API engineering standards

## When to apply

- Building an ASP.NET Core service using Minimal API endpoints (`app.MapGet`, `MapPost`, route groups).
- Small services, prototypes, edge/BFF layers, or teams that prefer a functional endpoint-first layout.
- Load this skill **instead of** [dotnet-clean-architecture-engineering](../dotnet-clean-architecture-engineering/SKILL.md), not alongside it.
- Pair with [dotnet-engineering](../dotnet-engineering/SKILL.md) — this skill owns endpoint routing, model binding, and error middleware; `dotnet-engineering` owns everything else.
- Add [dotnet-microservice-patterns](../dotnet-microservice-patterns/SKILL.md) if the service participates in a distributed system.

## Instructions

1. Load the reference file below relevant to your change (endpoint layout, validation, error middleware).
2. Endpoints stay thin — parse input, call an injected service, return a typed result.
3. Business logic lives in a service class (behind an interface). Endpoints do not touch `DbContext` directly.
4. Errors flow through **middleware** (an `IExceptionHandler` or exception-handling middleware) that emits ProblemDetails — not through per-endpoint try/catch.
5. Validation lives in **endpoint filters** — one filter that runs the request's FluentValidation validator and short-circuits with `ValidationProblemDetails` on failure.
6. Project layout is typically one project or a small two-project split (`Api` + `Application`). No forced layer hierarchy.

## Reference material

| Topic | File |
|--------|------|
| Program.cs, route groups, endpoint layout | [reference/minimal-api-standards.md](reference/minimal-api-standards.md) |
| Organizing endpoints (extension methods, feature folders) | [reference/endpoint-organization.md](reference/endpoint-organization.md) |
| Validation via endpoint filter + model binding | [reference/validation-and-model-binding.md](reference/validation-and-model-binding.md) |
| Global error handling middleware + ProblemDetails | [reference/error-handling.md](reference/error-handling.md) |

## Cross-references

- Language rules: [dotnet-engineering / csharp-standards](../dotnet-engineering/reference/csharp-standards.md)
- Data access: [dotnet-engineering / ef-core-standards](../dotnet-engineering/reference/ef-core-standards.md)
- Testing: [dotnet-engineering / xunit-test-standards](../dotnet-engineering/reference/xunit-test-standards.md) and [integration-test-standards](../dotnet-engineering/reference/integration-test-standards.md)
- Security: [dotnet-engineering / security-standards](../dotnet-engineering/reference/security-standards.md)


---

## Next skills (installed separately)

This skill may suggest the skills below. They are not installed with it. Before you suggest one, check whether it is already installed. If it is not, tell the user and give them its portal page, which has the install command:

- `dotnet-microservice-patterns` (.NET Microservice Patterns): https://ai-kit.dev.coherentprojects.net/skills/dotnet-microservice-patterns
