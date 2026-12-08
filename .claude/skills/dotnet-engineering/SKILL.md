---
id: dotnet-engineering
name: .NET Engineering Standards
activity: build
description: ".NET 8 / C# and ASP.NET Core engineering standards for this starter kit: language rules, EF Core, xUnit + FluentAssertions + Testcontainers, integration tests, security, and REST/API contract prompt. Style-agnostic — pair with either dotnet-minimal-api-engineering or dotnet-clean-architecture-engineering. Use when writing or reviewing C# services, tests, EF Core code, or minimal API contracts."
role: developer
context: [standards, testing, security]
tags: [dotnet, csharp, aspnet-core, testing, security]
next: [dotnet-minimal-api-engineering, dotnet-clean-architecture-engineering]
source: starter-kit
imported: 2026-09-17
stage: early
upstream_version: ""
upstream_path: stages/1-early-stage/software-development/back-end/dotnet/skills/dotnet-engineering
---

<!-- Tool: Claude Code -->
<!-- Interactive mode: When this skill presents numbered options (e.g., "1. ...", "2. ..."),
     use the AskUserQuestion tool with those options as predefined choices.
     This lets the user click to select instead of typing.
     Always wait for the user's selection before proceeding to the next step. -->

# .NET engineering standards

## When to apply

- Implementing or refactoring C# / ASP.NET Core code in projects that adopt these rules.
- Writing unit tests (xUnit + FluentAssertions) or integration tests (Testcontainers) aligned with the repo's conventions.
- Writing or modifying EF Core code — DbContext, entity configuration, migrations, LINQ queries. See [ef-core-standards.md](reference/ef-core-standards.md) for runtime/query rules and [ef-core-entity-configuration.md](reference/ef-core-entity-configuration.md) for entity type configuration, naming conventions, indexes, and relationships.
- Adding a data-access abstraction — teams **generate** a `IRepository<TEntity>` and `IUnitOfWork` in their own codebase (no package install); see [repository-standards.md](reference/repository-standards.md) and [unit-of-work-standards.md](reference/unit-of-work-standards.md).
- Drafting a minimal API contract from a feature spec (prompt `api-contract-from-spec`).
- Pairing with the chosen style skill — [dotnet-minimal-api-engineering](../dotnet-minimal-api-engineering/SKILL.md) or [dotnet-clean-architecture-engineering](../dotnet-clean-architecture-engineering/SKILL.md) — which owns routing, endpoint/controller layout, and error-shape decisions.
- Pairing with prompts (`implement-small-feature`, `refactor-code`, `tdd-workflow`, `api-contract-from-spec`) that reference this skill.

## Instructions

1. Load the relevant reference file below before changing code, tests, or API shapes.
2. Prefer explicit, testable behavior over clever abstractions; match existing project patterns when they conflict with generic advice.
3. This skill is **style-agnostic** — nothing here says anything about controllers vs endpoint routing, or Clean-Arch layers vs single-project layouts. Those decisions live in the style skill.
4. Runtime baseline is **.NET 8 LTS**. Where .NET 9 changes a rule, the reference file calls it out inline; otherwise assume .NET 8 semantics.
5. For Bitbucket-friendly docs, keep lists tight (blank line after section headers before lists; no blank lines between numbered steps in one sequence).

## Reference material

| Topic | File |
|--------|------|
| C# language rules | [reference/csharp-standards.md](reference/csharp-standards.md) |
| EF Core | [reference/ef-core-standards.md](reference/ef-core-standards.md) |
| EF Core entity configuration | [reference/ef-core-entity-configuration.md](reference/ef-core-entity-configuration.md) |
| Repository (generic, generated) | [reference/repository-standards.md](reference/repository-standards.md) |
| Unit of Work (generated) | [reference/unit-of-work-standards.md](reference/unit-of-work-standards.md) |
| xUnit unit tests | [reference/xunit-test-standards.md](reference/xunit-test-standards.md) |
| Integration tests (Testcontainers) | [reference/integration-test-standards.md](reference/integration-test-standards.md) |
| Security | [reference/security-standards.md](reference/security-standards.md) |
| API contract (pointer) | [reference/api-contract-from-spec.md](reference/api-contract-from-spec.md) |

## Cursor / Claude Code

- **Cursor:** Copy or symlink `SKILL.md` and `reference/` under `.cursor/skills/dotnet-engineering/` if you want the agent to load this skill project-wide.
- **Claude Code:** Install standards skill folders from [skills/](../) into `.claude/skills/`; the prompts in `prompts/` reference this standards skill for engineering and API contract helpers.


---

## Next skills (installed separately)

This skill may suggest the skills below. They are not installed with it. Before you suggest one, check whether it is already installed. If it is not, tell the user and give them its portal page, which has the install command:

- `dotnet-minimal-api-engineering` (.NET Minimal API Engineering): https://ai-kit.dev.coherentprojects.net/skills/dotnet-minimal-api-engineering
- `dotnet-clean-architecture-engineering` (.NET Clean Architecture Engineering): https://ai-kit.dev.coherentprojects.net/skills/dotnet-clean-architecture-engineering
