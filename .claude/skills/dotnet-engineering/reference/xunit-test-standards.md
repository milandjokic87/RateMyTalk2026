---
description: xUnit + FluentAssertions unit test standards — naming, AAA, assertions, mocking (Moq/NSubstitute), async, theories.
---

# xUnit unit test standards

Committed stack: **xUnit 3.*** as the test runner, **FluentAssertions** for assertions, **Moq** or **NSubstitute** for mocks (project chooses one and sticks with it). Integration tests using **Testcontainers** live in [`integration-test-standards.md`](integration-test-standards.md).

> **Version constraints:**
> - Pin **xUnit** to `3.*` — v3 is required for `ValueTask`-returning `IAsyncLifetime` members and `IAsyncDisposable` test-class disposal; v2 uses `Task` returns and does not dispose `IAsyncDisposable`. xUnit v3 ships under the package id `xunit.v3` (not `xunit`, which tops out at 2.x). A v3 test project must also be an executable (`<OutputType>Exe</OutputType>` in the `.csproj`).
>   ```xml
>   <OutputType>Exe</OutputType>
>
>   <PackageReference Include="xunit.v3" Version="3.*" />
>   <PackageReference Include="xunit.runner.visualstudio" Version="3.*" />
>   <PackageReference Include="Microsoft.NET.Test.Sdk" Version="17.*" />
>   ```
> - Pin **FluentAssertions** to `7.*`. Version 8.0.0 introduced a commercial licence for non-open-source use; v7.x remains Apache-2.0.
>   ```xml
>   <PackageReference Include="FluentAssertions" Version="7.*" />
>   ```

## General testing principles

- Tests verify observable behavior, not implementation details.
- Tests are deterministic and repeatable.
- One test = one behavior.
- A failing test must explain WHY it failed without opening the source.

## Naming

Test method names follow:

```
GivenCondition_WhenMethodName_ThenExpectedBehavior
```

- PascalCase (C# convention — unlike JUnit's camelCase).
- The method name must fully describe the behavior without reading the body.
- Avoid `Test1`, `HappyPath`, `TestSomething`.
- `[Trait("Category", "...")]` for grouping (e.g. `Fast`, `Integration`).

Examples:

- `GivenValidCredentials_WhenLogin_ThenReturnsToken`
- `GivenExpiredToken_WhenRefresh_ThenThrowsUnauthorizedException`
- `GivenDuplicateEmail_WhenCreateUser_ThenThrowsConflictException`

## Test file / class layout

- One test class per production class — named `<ClassUnderTest>Tests`.
- Class is `public` (xUnit reflects over `public` types).
- Fields for the SUT and its mocks; construct the SUT in the constructor.
- Use `IClassFixture<T>` for shared setup across tests in one class; `ICollectionFixture<T>` when it must be shared across multiple classes.

```csharp
public class UserServiceTests
{
    private readonly Mock<IRepository<User>> _users = new();
    private readonly Mock<IUnitOfWork> _unitOfWork = new();
    private readonly Mock<ILogger<UserService>> _logger = new();
    private readonly UserService _sut;

    public UserServiceTests()
    {
        _sut = new UserService(_users.Object, _unitOfWork.Object, _logger.Object);
    }

    [Fact]
    public async Task GivenExistingUser_WhenGetByIdAsync_ThenReturnsDto()
    {
        var user = new User { Id = Guid.NewGuid(), Email = "test@example.com", Name = "Test", PasswordHash = "x" };
        _users
            .Setup(r => r.FirstOrDefaultAsync(
                It.IsAny<Expression<Func<User, bool>>>(),
                It.IsAny<CancellationToken>()))
            .ReturnsAsync(user);

        var result = await _sut.GetByIdAsync(user.Id, CancellationToken.None);

        result.Id.Should().Be(user.Id);
        result.Email.Should().Be(user.Email);
    }
}
```

## Arrange – Act – Assert (AAA)

- Structure every test with blank lines separating the three sections.
- Do not use comments to label AAA sections; the whitespace and naming carry the intent.
- Do not mix assertions with setup logic.

## Assertions

- Use **FluentAssertions** (`result.Should().Be(...)`) — do not mix with `Assert.Equal(...)` in the same project.
- One primary behavior per test. Related assertions on the same result are fine.
- Assert on observable outcomes, not the presence of a call unless the interaction *is* the behavior.

```csharp
result.Should().NotBeNull();
result.Items.Should().HaveCount(3);
result.Items.Should().OnlyContain(u => u.Role == "user");
```

## Exceptions

Use FluentAssertions' async helpers.

```csharp
await FluentActions
    .Invoking(() => _sut.GetByIdAsync(missingId, CancellationToken.None))
    .Should().ThrowAsync<NotFoundException>()
    .WithMessage("*User with id*");
```

- Verify the exception type first; the message only when it carries semantics tested elsewhere.
- Do not use `try/catch` in tests unless unavoidable (interacting with a legacy API).

## Theories and parameterized tests

- `[Theory]` + `[InlineData]` for small, static input sets.
- `[MemberData]` for larger or dynamic sets.
- `[ClassData]` when the data itself needs isolation.
- Every theory case must still verify one behavior — do not fold unrelated tests into one theory.

```csharp
[Theory]
[InlineData("a@example.com")]
[InlineData("b@example.com")]
public async Task GivenExistingEmail_WhenCreateUser_ThenThrowsConflictException(string email)
{
    _users
        .Setup(r => r.AnyAsync(
            It.IsAny<Expression<Func<User, bool>>>(),
            It.IsAny<CancellationToken>()))
        .ReturnsAsync(true);

    var request = new CreateUserRequest(email, "Password123!", "Test");

    await FluentActions
        .Invoking(() => _sut.CreateAsync(request, CancellationToken.None))
        .Should().ThrowAsync<ConflictException>();
}
```

## Mocking

- Mock only external dependencies (repositories, external APIs, `IDateTimeProvider`, `ITokenService`).
- Do not mock the SUT.
- Do not mock records, value objects, or DTOs.
- Prefer strict mocks (`MockBehavior.Strict`) when the interaction is the behavior; default (loose) otherwise.
- Verify calls only when the interaction is the behavior — do not double-assert state and interaction on the same test.

### Mocking repositories and the Unit of Work

The generic `IRepository<T>` methods take expression trees, so match them with `It.IsAny<Expression<Func<T, bool>>>()` (add `using System.Linq.Expressions;`). Match the token with `It.IsAny<CancellationToken>()`.

```csharp
_users
    .Setup(r => r.AnyAsync(
        It.IsAny<Expression<Func<User, bool>>>(),
        It.IsAny<CancellationToken>()))
    .ReturnsAsync(false);
```

Verify a save only when the persistence *is* the behavior under test:

```csharp
_unitOfWork.Verify(u => u.SaveChangesAsync(It.IsAny<CancellationToken>()), Times.Once);
```

Do **not** mock `Queryable()` — expression-tree composition against a mocked `IQueryable` does not exercise the EF Core provider. Cover `Queryable()` paths with integration tests (Testcontainers) instead; see [`integration-test-standards.md`](integration-test-standards.md).

## Async tests

- Return `Task` — never `async void`.
- Await every asynchronous call.
- Never use `Task.Result` / `.Wait()` / `.GetAwaiter().GetResult()` in tests.

## Time, randomness, environment

- Do not depend on `DateTime.UtcNow` — inject an `IClock` / `TimeProvider` (`.NET 8` ships `TimeProvider`) and control it in tests.
- Do not use `Random` without a seed; prefer deterministic test data.
- Tests must not depend on environment variables or configuration outside their own setup.
- Tests must not rely on execution order — do not use `[Collection]` to serialize unless the shared resource genuinely requires it.

## Test data builders

Use small builder classes / factory methods for anything used in more than two tests. Never copy-paste large object literals across tests.

```csharp
private static User BuildUser(string email = "test@example.com", string role = "user") =>
    new User
    {
        Id = Guid.NewGuid(),
        Email = email,
        Name = "Test",
        Role = role,
        PasswordHash = "irrelevant",
        CreatedAt = DateTime.UtcNow
    };
```

## Comments in tests

Do not write comments in test bodies. Test intent must be expressed through the method name, the AAA structure, and expressive assertions. If a test needs a comment, refactor it.

## Anti-patterns to avoid

- Tests that pass but assert nothing.
- Over-mocked tests where every collaborator is stubbed and the "assertion" is a `Verify` on the same mock.
- Testing private methods directly (make them internal + `InternalsVisibleTo` if truly needed).
- Sleeping / arbitrary delays.
- Ignoring flaky tests instead of fixing them.

## Code review checklist for tests

- Does the test name fully describe the behavior?
- Would a failure message be immediately clear?
- Is the test isolated from unrelated concerns?
- Is mocking justified — no mock of the SUT?
- Could a simpler test achieve the same goal?
