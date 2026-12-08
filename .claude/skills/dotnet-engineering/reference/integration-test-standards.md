---
description: Integration test standards — Testcontainers, WebApplicationFactory, real DB, cleanup, API tests.
---

# Integration test standards

Committed stack: **xUnit 3.* + FluentAssertions + Testcontainers + `WebApplicationFactory<T>`**. Real database (SQL Server / Postgres / whatever the service uses) in a container per test run. No mocks for infrastructure.

> **Version constraints:**
> - Pin **xUnit** to `3.*` — `IAsyncLifetime` uses `ValueTask` return types in v3, and v3 disposes `IAsyncDisposable` test classes; v2 declares `Task` returns and silently skips `IAsyncDisposable` teardown, so cleanup never runs. xUnit v3 ships under the package id `xunit.v3` (not `xunit`, which tops out at 2.x). A v3 test project must also be an executable (`<OutputType>Exe</OutputType>` in the `.csproj`).
>   ```xml
>   <OutputType>Exe</OutputType>
>
>   <PackageReference Include="xunit.v3" Version="3.*" />
>   <PackageReference Include="xunit.runner.visualstudio" Version="3.*" />
>   <PackageReference Include="Microsoft.NET.Test.Sdk" Version="17.*" />
>   ```
> - Pin **FluentAssertions** to `7.*` — see [`xunit-test-standards.md`](xunit-test-standards.md) for the licence rationale and `PackageReference`.

## Location and scope

- Integration tests live in a sibling project named `<Service>.IntegrationTests` (or `tests/<Service>.IntegrationTests/`).
- Do not mix integration and unit tests in the same project — CI runs them separately.

Integration tests verify:

- Wiring between components (DI graph, options, middleware).
- Configuration correctness.
- Real database behavior (migrations, constraints, EF Core query translation).
- External-service interaction with a container or an authorized test sandbox.

Integration tests are **not** unit tests. They may be slower but must still be deterministic.

## Required for every new endpoint

Every new public HTTP endpoint gets at least one integration test that:

- Boots the app via `WebApplicationFactory<Program>` (or the endpoint-testing helper for Minimal API).
- Hits the endpoint through `HttpClient`.
- Asserts HTTP status and the response body shape.
- Runs against a real database instance (Testcontainers) — no `UseInMemoryDatabase`.

## Testcontainers pattern

Use a shared fixture (`IAsyncLifetime`) to start the container once per test class or collection, apply migrations on startup, and tear it down at the end.

```csharp
public class DatabaseFixture : IAsyncLifetime
{
    private readonly MsSqlContainer _container = new MsSqlBuilder()
        .WithPassword(
            Environment.GetEnvironmentVariable("TEST_DB_PASSWORD")
                ?? "Local_Test_Only_P@ssword1!")  // override via env var in CI
        .Build();

    public string ConnectionString => _container.GetConnectionString();

    public async ValueTask InitializeAsync()
    {
        await _container.StartAsync();

        var options = new DbContextOptionsBuilder<AppDbContext>()
            .UseSqlServer(ConnectionString)
            .Options;

        await using var context = new AppDbContext(options);
        await context.Database.MigrateAsync();
    }

    public ValueTask DisposeAsync() => _container.DisposeAsync();
}
```

Share the fixture across test classes with an xUnit collection definition:

```csharp
[CollectionDefinition(nameof(DatabaseCollection))]
public class DatabaseCollection : ICollectionFixture<DatabaseFixture>
{
    // Intentionally empty — xUnit uses this class only to associate
    // the collection name with the shared DatabaseFixture.
}
```

## WebApplicationFactory

Override the DB connection string so the running app uses the container. Do not replace the `DbContext` with an in-memory provider.

```csharp
public class ApiFactory : WebApplicationFactory<Program>
{
    private readonly string _connectionString;
    public ApiFactory(string connectionString) => _connectionString = connectionString;

    protected override void ConfigureWebHost(IWebHostBuilder builder)
    {
        builder.UseSetting("ConnectionStrings:Default", _connectionString);
        builder.UseEnvironment("Testing");
    }
}
```

Test class:

```csharp
[Collection(nameof(DatabaseCollection))]
[Trait("Category", "Integration")]
public class UsersEndpointTests : IAsyncDisposable
{
    private readonly ApiFactory _factory;
    private readonly HttpClient _client;
    private readonly Func<AppDbContext> _newContext;
    private readonly List<Guid> _createdIds = [];

    public UsersEndpointTests(DatabaseFixture db)
    {
        _factory = new ApiFactory(db.ConnectionString);
        _client = _factory.CreateClient();
        _newContext = () => new AppDbContext(
            new DbContextOptionsBuilder<AppDbContext>().UseSqlServer(db.ConnectionString).Options);
    }

    public async ValueTask DisposeAsync()
    {
        await using var ctx = _newContext();
        ctx.Users.RemoveRange(ctx.Users.Where(u => _createdIds.Contains(u.Id)));
        await ctx.SaveChangesAsync();
        await _factory.DisposeAsync();
    }

    [Fact]
    public async Task GivenExistingUser_WhenGetById_ThenReturns200WithUser()
    {
        Guid id;
        await using (var ctx = _newContext())
        {
            var user = new User
            {
                Id = Guid.NewGuid(),
                Email = $"it-{Guid.NewGuid()}@test.local",
                Name = $"it-{Guid.NewGuid()}",
                PasswordHash = "x"
            };
            ctx.Users.Add(user);
            await ctx.SaveChangesAsync();
            id = user.Id;
            _createdIds.Add(id);
        }

        var response = await _client.GetAsync($"/api/users/{id}");

        response.StatusCode.Should().Be(HttpStatusCode.OK);
        var dto = await response.Content.ReadFromJsonAsync<UserDto>();
        dto!.Id.Should().Be(id);
    }
}
```

## Test isolation

- Each test class owns its data lifecycle. Cleanup is **required** even if the test fails.
- Do not rely on data left by a previous test.
- Prefix test-owned records so cleanup is targeted (`Name = "it-<Guid>"`) rather than truncating tables.
- For fully parallel test classes, use per-class databases or per-class schemas (Testcontainers gives you cheap fresh containers).

## Authentication in integration tests

- Do not embed real credentials.
- Register a test authentication scheme in `ConfigureWebHost` that emits a `ClaimsPrincipal` with the desired claims. Assert authorization behavior through this scheme.

## External services

- Use official test containers (`RedisContainer`, `PostgreSqlContainer`, `RabbitMqContainer`) or the vendor's official test SDK.
- If the real cloud service is required (AWS S3, Azure Blob), use a *test-only* resource, prefix all resource names, and clean up in `DisposeAsync`.

## AWS / cloud integration tests

If a class talks to a cloud service, an integration test **must** verify:

- The service has sufficient IAM permissions.
- The interaction works end-to-end against a real (test) resource.
- All created data is deleted on teardown.

Never point integration tests at production resources.

## Test categorization and CI

- Mark integration tests with `[Trait("Category", "Integration")]`.
- CI has a separate stage that runs `dotnet test --filter "Category=Integration"`.
- Unit tests must remain fast; integration tests may take minutes.

## Anti-patterns

- Mocking the database in integration tests (defeats the purpose).
- Reusing production cloud resources.
- Skipping cleanup logic.
- Tests that only assert "no exception thrown".
- Treating an integration test as if it were a unit test (single class, all mocks).
