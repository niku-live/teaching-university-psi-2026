# 5. Unit and integration test coverage is at least 80%, with unit, integration and front-end tests

[← Checklist](../checklist.qmd) · [Index](README.md)

## What it means

The same requirement as [Deadline 2](../../../Lecture09/checklist/examples/07-tests-and-coverage.md) - read that page first for what unit and integration tests are and how to measure coverage. What changes for Deadline 3:

- The bar goes from **50% to 80%** coverage of **your** code, counted as **one total for the back-end and the front-end together** (covered lines of both / all lines of both, and the same for branches), with generated code (migrations, the model snapshot, OpenAPI, compiler-generated code) excluded. A big untested front-end pulls the total down, just as an untested service does.
- **Three kinds of tests are required, in a balanced mix:**
  - **front-end** tests of real screens and interactions: at least **15%** of **all** your tests (or the back-end exception below);
  - back-end **unit** tests: at least **25%** of your back-end tests;
  - back-end **integration** tests (the real API through `WebApplicationFactory`, against a real relational database): at least **25%** of your back-end tests.
- **Everything new since Deadline 2 is tested too**: new endpoints, the startup migration, health checks, the code that records your custom metrics.
- The tests run in **CI** on every pull request (requirement 7), so "it passes on my machine" isn't the proof any more - the green check is.

### Why a mix, and how it's counted

Each kind catches different bugs. Unit tests are fast and precise about rules; integration tests catch routing, validation, JSON, DI registrations and SQL; front-end tests catch what the user actually sees. A suite of 300 unit tests and one integration test never checks that the pieces fit together; a suite that tests everything through the API is slow and can't tell you *which* rule broke.

- Count **test methods**: each `[Fact]` and each `[Theory]` once (not each `InlineData` row), each `it`/`test` on the front-end.
- A test counts as **integration** when it goes through the real application (`WebApplicationFactory`, a real database). A service test with the EF in-memory provider is a unit test.
- Example: 120 back-end tests -> at least 30 unit and at least 30 integration tests (80 unit + 40 integration is fine; 118 unit + 2 integration is not), and at least 22 front-end tests, so the front-end is at least 15% of all tests (22 of 142).
### The back-end exception: no front-end tests, 95% back-end

If your team thinks it is too late to start front-end tests, you can skip them: the front-end share doesn't apply when your **back-end** tests reach at least **95% line coverage and 95% branch coverage** (both: the lower of the two must be at least 95%). In that case:

- the coverage requirement is checked on the back-end alone, at 95% line **and** branch, instead of the combined 80%;
- the 25/25 unit/integration split still applies, and placeholder tests still don't count;
- bring the back-end report with both numbers. ReportGenerator shows line and branch coverage side by side.

Branch coverage counts each side of every `if`, `switch`, `??` and `?:`. 95% branch coverage means the error paths and edge cases are tested, not only the happy path - which is why it's an alternative to front-end tests and not an easier route.

- Keep your test projects (or folders) split into `Unit/` and `Integration/` - then you and I can both see the mix at a glance.

### Line and branch coverage: the lower one counts

- **Line coverage**: the share of lines that ran during the tests.
- **Branch coverage**: the share of decision outcomes that ran - both sides of every `if`, every `case` of a `switch`, both sides of `??` and `?:`.

Both are measured, and the **lower** of the two is checked against 80%. Branch coverage is usually the lower one: one happy-path test runs every line of `if (session.IsFull) return Conflict(); ...` except one, but only half of its branches. A team with 84% lines and 67% branches has 67%, and doesn't meet the requirement.

ReportGenerator shows **Line coverage** and **Branch coverage** next to each other on the summary page, for the combined report too. Make sure the front-end report includes branches (Jest and Vitest's `cobertura` reporters do).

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

**A front-end test of a real interaction** (StudySpot, Lecture 8: `CoolApp.Client/tests/StudySessions.test.js`, Jest + React Testing Library, `fetch` mocked)

```jsx
it('shows client-side errors and does not call the API when the form is empty', async () => {
  render(<StudySessions />);
  await screen.findByText('Pull request etiquette');

  fireEvent.click(screen.getByRole('button', { name: 'Create session' }));

  expect(screen.getByText('Topic is required.')).toBeTruthy();
  // Only the initial GET of the list - no POST was sent.
  expect(global.fetch).toHaveBeenCalledTimes(1);
});
```

**Front-end coverage**: `npm test -- --coverage` (Jest) or `vitest run --coverage`, with the `cobertura` reporter. Set `collectCoverageFrom` (Jest) or `coverage.include` (Vitest) to all of `src/`, so files no test imports count as 0% instead of disappearing from the report. For the combined total, pass both Cobertura files to one ReportGenerator run, as StudySpot does in WALKTHROUGH-08 step 10: `dotnet reportgenerator "-reports:TestResults/coverage.cobertura.xml;CoolApp.Client/coverage/cobertura-coverage.xml" -targetdir:coverage-report ...`. Its summary line is the combined number.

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

// Placeholders: they don't count towards the mix, and a pattern of them costs points.
public class UnitTest1 { [Fact] public void Test1() => Assert.True(true); }
// test('renders without crashing', () => { render(<App />); });   // and nothing else on the front-end

// Excluding the hard classes from coverage to reach 80%.
[ExcludeFromCodeCoverage] public class GameHub : Hub { /* the most complex code in the app */ }
```

## Common mistakes

- No front-end tests at all, or one token test. The front-end needs at least 15% of all tests, unless you use the back-end exception.
- Front-end coverage measured only over the few files the tests import, so the combined total looks better than it is.
- Excluding real code (services, hubs, controllers) from the coverage report. Exclude **generated** code only, and be ready to say what you excluded and why.
- Integration tests that need something only one laptop has (a local database, a file). In CI they fail, so the team turns them off. Use SQLite or Testcontainers, so they run anywhere.
- Coverage measured on one member's machine with a different set of tests than CI runs.
- Leaving tests for the last week. Each feature PR should bring its own tests - reviewers can ask "where's the test for this?"

## Questions you may be asked

- Show the report. What's excluded, and why?
- Which important code is still not covered? What would you test next?
- Show one unit test and one integration test that **you** wrote since Deadline 2. How many of each do you have?
- Show a front-end test. What does it check that a back-end test can't?
- What's your combined back-end + front-end coverage, line and branch? Which one is lower, and where are the untested branches?
- How do your integration tests get their own database? Do they run in CI?
- This test passes. Change the code so it's wrong - does the test fail?

## Further reading

- [Deadline 2: tests and coverage](../../../Lecture09/checklist/examples/07-tests-and-coverage.md)
- [Theory lecture 7: Testing](https://github.com/smagurauskas/software-engineering/blob/main/07-testing.qmd)
- [StudySpot WALKTHROUGH-08](https://github.com/niku-live/teaching-university-psi-2026-playground/blob/main/WALKTHROUGH-08.md) (tests and coverage) and [WALKTHROUGH-10](https://github.com/niku-live/teaching-university-psi-2026-playground/blob/main/WALKTHROUGH-10.md) (mutation testing: are your tests actually checking anything?)
