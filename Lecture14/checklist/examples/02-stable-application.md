# 2. The application is in a stable state

[← Checklist](../checklist.qmd) · [Index](README.md)

## What it means

Stable means **it works, on `main`, for anyone, for every flow** - not only for the one flow you rehearsed:

- `main` builds and the tests pass (your CI pipeline from requirement 7 proves it).
- The app starts from a fresh clone by following your README, with an empty database (migrations from requirement 6 create the schema).
- Every feature you show works. Unfinished features are finished or **removed** from the UI.
- Errors appear only where they're expected - invalid input, a conflict, a lost connection - and the user gets a message they can act on.
- I may ask for **additional user flows** during the presentation, so the whole app has to hold up.

## ✅ Good

**Errors the user can act on** (StudySpot, Lectures 9 and 11)

```csharp
// The API: one global handler turns our exception into a 409 with a problem details body,
// instead of a 500 with a stack trace.
public class StudySessionConflictExceptionHandler(IProblemDetailsService problemDetails) : IExceptionHandler { /* ... */ }
```

```jsx
// The front-end (an illustration): a different message for each cause, and a way out.
if (error.status === 409) return <Alert>Someone else changed this session. Reload to see their changes.</Alert>;
if (error.status === 0)   return <Alert>Can't reach the server. Check your connection and <button onClick={retry}>try again</button>.</Alert>;
```

**Loading and empty states** (Lecture 11): a spinner while loading, "No sessions for this course yet - create the first one" instead of an empty table.

**A fresh-clone check before the presentation**

```bash
git clone <your repo> fresh && cd fresh
# follow your README exactly, nothing else
dotnet test
dotnet run --project YourApp.Api
```

If you needed anything not written in the README, add it to the README.

## ❌ Bad

- A blank page, `Unexpected token '<' in JSON`, or `[object Object]` when something fails.
- A 500 with a stack trace shown to the user.
- "This button doesn't work yet, let's skip it."
- The demo only works with the data that's already on one laptop.
- The app only starts after "run this SQL script first" or "ask Tomas for the appsettings file".
- Data lost after a restart, or two users overwriting each other's changes silently.

## Common mistakes

- Merging a big feature the night before the presentation. Freeze big features a few days before and spend the last days fixing.
- Testing only the happy path by hand. Try: empty input, very long input, double-clicking a button, refreshing in the middle of a flow, two browser windows at once.
- Front-end URLs hardcoded to `http://localhost:5xxx`, so it breaks on any other machine or when hosted.

## Questions you may be asked

- Show me a flow that wasn't in your demo.
- What happens if I enter nothing here? A very long text? Click twice?
- What does the user see if the API is down?
- How would a new team member start the app from scratch?

## Further reading

- [Lecture 11: UI/UX in practice](../../../Lecture11/README.md) - loading states, errors per cause, focus, empty states.
- [Theory lecture 10: UI/UX](https://github.com/smagurauskas/software-engineering/blob/main/10-ui-ux.qmd)
