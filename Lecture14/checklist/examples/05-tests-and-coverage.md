# 5. Unit and integration test coverage is at least 80%

[← Checklist](../checklist.qmd) · [Index](README.md)

## What it means

The same requirement as [Deadline 2](../../../Lecture09/checklist/examples/07-tests-and-coverage.md) - read that page first for what unit and integration tests are and how to measure coverage. What changes for Deadline 3:

- The bar goes from **50% to 80%** line coverage of **your** code, with generated code (migrations, the model snapshot, OpenAPI, compiler-generated code) excluded.
- **Both kinds still count.** Integration tests (the real API through `WebApplicationFactory`, against a real relational database) must be a real part of the suite, not one token test next to hundreds of unit tests.
- **Everything new since Deadline 2 is tested too**: new endpoints, the startup migration, health checks, the code that records your custom metrics.
- The tests run in **CI** on every pull request (requirement 7), so "it passes on my machine" isn't the proof any more - the green check is.

Going from 50% to 80% is mostly about **error paths and edge cases**: the 404, the 409, the validation failure, the empty list, the full session. Those are also the flows I may ask you to show live (requirement 2).

## ✅ Good

**Test the error paths, not just the happy path**

```csharp
[Fact]
public async Task Join_WhenSessionIsFull_Returns409WithProblemDetails()
{
    var session = await CreateSessionAsync(capacity: 1);
    await JoinAsync(session.Id, "first@student.lt");

    var response = await JoinAsync(session.Id, "second@student.lt");

    Assert.Equal(HttpStatusCode.Conflict, response.StatusCode);
    var problem = await response.Content.ReadFromJsonAsync<ProblemDetails>(Cancellation);
    Assert.Equal("The session is full", problem!.Title);
}
```

**Test the deployment pieces** (StudySpot, Lecture 13): a health check test that starts the app without a reachable database and expects `/health/live` = 200 and `/health/ready` = 503; an options test that expects the app to refuse to start with an invalid setting.

**Find what's missing with the report, then decide**

```bash
dotnet test --coverage --coverage-output-format cobertura --coverage-output coverage.cobertura.xml
dotnet reportgenerator -reports:**/coverage.cobertura.xml -targetdir:coverage-report "-classfilters:-*Migrations*;-Microsoft.AspNetCore.OpenApi.Generated*;-System.Runtime.CompilerServices*"
```

Open `coverage-report/index.html`, sort by coverage, and start with the **important** classes that are low (services, controllers, hubs) - not with whatever is easiest to cover.

**Show it in CI** (optional, but it's also a good extra gate for requirement 7): fail the pipeline when coverage drops below 80%, or post the summary on the pull request.

## ❌ Bad

```csharp
// Tests written only to move the number: no behaviour checked.
[Fact] public void Dto_Properties() { var dto = new SessionDto { Topic = "x" }; _ = dto.Topic; }

// Calling every endpoint without asserting anything.
[Theory, InlineData("/api/a"), InlineData("/api/b"), InlineData("/api/c")]
public async Task Endpoints(string url) => await _client.GetAsync(url);

// Excluding the hard classes from coverage to reach 80%.
[ExcludeFromCodeCoverage] public class GameHub : Hub { /* the most complex code in the app */ }
```

## Common mistakes

- Excluding real code (services, hubs, controllers) from the coverage report. Exclude **generated** code only, and be ready to say what you excluded and why.
- Integration tests that need something only one laptop has (a local database, a file). In CI they fail, so the team turns them off. Use SQLite or Testcontainers, so they run anywhere.
- Coverage measured on one member's machine with a different set of tests than CI runs.
- Leaving tests for the last week. Each feature PR should bring its own tests - reviewers can ask "where's the test for this?"

## Questions you may be asked

- Show the report. What's excluded, and why?
- Which important code is still not covered? What would you test next?
- Show one unit test and one integration test that **you** wrote since Deadline 2.
- How do your integration tests get their own database? Do they run in CI?
- This test passes. Change the code so it's wrong - does the test fail?

## Further reading

- [Deadline 2: tests and coverage](../../../Lecture09/checklist/examples/07-tests-and-coverage.md)
- [Theory lecture 7: Testing](https://github.com/smagurauskas/software-engineering/blob/main/07-testing.qmd)
- [StudySpot WALKTHROUGH-08](https://github.com/niku-live/teaching-university-psi-2026-playground/blob/main/WALKTHROUGH-08.md) (tests and coverage) and [WALKTHROUGH-10](https://github.com/niku-live/teaching-university-psi-2026-playground/blob/main/WALKTHROUGH-10.md) (mutation testing: are your tests actually checking anything?)
