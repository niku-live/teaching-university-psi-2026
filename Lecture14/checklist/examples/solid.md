# SOLID principles

[← Checklist](../checklist.qmd) · [Index](README.md)

## What it means

SOLID isn't a separate numbered requirement, but this year it's checked **strictly**: violations that run through the code cost points at Deadline 3 (see "Common problems that cost points" in the checklist). We applied it to StudySpot in [Lecture 6](../../../Lecture06/README.md) ([WALKTHROUGH-06](https://github.com/niku-live/teaching-university-psi-2026-playground/blob/main/WALKTHROUGH-06.md)), and the theory is in [theory lecture 4: SOLID](https://github.com/smagurauskas/software-engineering/blob/main/04-solid.qmd).

One slip is a review comment. A **pattern** (most services are 300+ lines, every controller talks to the `DbContext`) costs points. Over-applying SOLID (an interface and a factory for everything) makes code worse too: every abstraction should have a reason.

Your weekly report's **SOLID** section lists what the automatic checks found in your repository: classes over 250 lines, big interfaces, dependencies registered without an interface. Start there.

## S - Single Responsibility: one reason to change

✅ **Good**: the controller handles HTTP, the service the rules, the repository the data (StudySpot, Lecture 6).

```csharp
public class StudySessionsController(IStudySessionService service) : ControllerBase
{
    public async Task<ActionResult<StudySessionDto>> GetById(int id, CancellationToken cancellationToken)
    {
        var session = await service.GetByIdAsync(id, cancellationToken);
        return session is null ? NotFound() : session.ToDto();
    }
}
```

❌ **Bad**: a 400-line `GameService` that creates lobbies, scores rounds, sends SignalR messages, reads files and formats emails. Or a controller that queries the `DbContext`, applies the business rules and builds the response itself.

**Fix**: split by use case (`LobbyService`, `ScoringService`, `RoundNotifier`), move rules out of controllers.

## O - Open/Closed: add new cases without editing old code

✅ **Good**: a new scoring mode is a new class.

```csharp
public interface IScoringRule { string Mode { get; } int Score(Guess guess); }
public sealed class DistanceScoring : IScoringRule { /* ... */ }
public sealed class TimeBonusScoring : IScoringRule { /* ... */ }
// The service picks the rule by Mode from IEnumerable<IScoringRule> injected by DI.
```

❌ **Bad**: the same `switch (mode)` copied in three services, edited by every feature PR.

```csharp
switch (game.Mode) { case "classic": ...; case "timed": ...; case "hardcore": ...; /* next PR adds another case here */ }
```

A single small `switch` that maps a value to a value is fine. It's a problem when it grows with every feature and is repeated.

## L - Liskov Substitution: every implementation keeps the contract

✅ **Good**: the EF repository and the in-memory test fake both behave the same way for callers (Lecture 6's "copies" gotcha: the service calls `UpdateAsync` explicitly, so it works with both).

❌ **Bad**

```csharp
public class ReadOnlySessionRepository : IStudySessionRepository
{
    public Task AddAsync(StudySession session, CancellationToken ct) => throw new NotImplementedException();
}
```

If a class can't do what the interface promises, the interface is wrong for it - see I.

## I - Interface Segregation: small interfaces for what callers need

✅ **Good**: `IStudySessionReader` for the pages that only read, `IStudySessionRepository` for the service that writes. Or simply small, focused interfaces per feature.

❌ **Bad**: one `IAppService` with 40 methods that every controller depends on, while each uses two.

## D - Dependency Inversion: depend on abstractions, get them from DI

✅ **Good**: `StudySessionService(IStudySessionRepository repository)`, registered in `Program.cs`. A test can pass a fake.

❌ **Bad**

```csharp
public class OrderService
{
    private readonly EfOrderRepository _repository = new(new AppDbContext());   // concrete, created by hand
    private readonly SmtpClient _smtp = new("smtp.example.com");               // can't be replaced in a test
}
```

This overlaps with the Deadline 2 Dependency Injection requirement, and it's checked again.

## Questions you may be asked

- Pick one of your classes: what is its one responsibility? What would make it change?
- This service is 350 lines. How would you split it?
- Where would a new game mode / payment method / notification type go? Which existing files would change?
- Show an interface with two implementations. Can callers tell them apart?
- Why does this class depend on an interface and not on the concrete class?
- Where did you decide **not** to add an abstraction, and why?

## Further reading

- [Theory lecture 4: SOLID](https://github.com/smagurauskas/software-engineering/blob/main/04-solid.qmd)
- [Lecture 6: SOLID in practice](../../../Lecture06/README.md) and [WALKTHROUGH-06](https://github.com/niku-live/teaching-university-psi-2026-playground/blob/main/WALKTHROUGH-06.md)
- [Theory lecture 14: Design patterns](https://github.com/smagurauskas/software-engineering/blob/main/14-design-patterns.qmd) - strategy, factory and decorator are common ways to follow O and D.
