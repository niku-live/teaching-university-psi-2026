# 4. The application is shown to solve the problem you defined

[← Checklist](../checklist.qmd) · [Index](README.md)

## What it means

At the start of the course every team defined a problem (in the README, in the first presentation). The final presentation closes that loop:

- **Remind us of the problem** as you defined it. If it changed during the semester, say how and why - that's fine, products change.
- **Show it solved** in the running app: one user's complete journey, from "I have this problem" to "it's solved".
- **No gaps in the main flow**: no "not implemented yet", no mock-up screens, no "imagine this button sends an email".
- **Production-ready**: nothing environment-specific is hardcoded. URLs, connection strings and keys come from configuration (appsettings + environment variables + user secrets), so the same build runs on a laptop, in CI and on a server.

Requirement 3 is *why* it matters; this one is *showing* that it works.

## ✅ Good

**Map the features to the problem** - a slide or a table in the README:

| Part of the problem | Feature that solves it | Shown in the demo |
|---------------------|------------------------|-------------------|
| Students don't know which sessions exist | Course filter + upcoming sessions list | ✔ |
| Sessions fill up and people show up anyway | Seat count, join/leave, "full" state | ✔ |
| Organizers don't know who's coming | Participant list for the organizer | ✔ |

**One end-to-end story in the demo**

> "Ona has an exam on Friday. She opens StudySpot, picks her course, sees two sessions with free seats, joins the one on Thursday. Lukas, the organizer, sees her on the list. The session is now full, so the next student sees 'Full' and creates a new one."

**Configuration from the environment** (StudySpot, Lecture 13)

```csharp
// Typed options, validated at startup: a wrong value stops the app with a clear message.
builder.Services.AddOptions<DatabaseOptions>()
    .Bind(builder.Configuration.GetSection(DatabaseOptions.Section))
    .ValidateDataAnnotations()
    .ValidateOnStart();
```

```bash
# The same image, configured from outside:
ConnectionStrings__StudySpot="Data Source=/data/studyspot.db" Database__MigrateOnStartup=true dotnet CoolApp.Api.dll
```

## ❌ Bad

- A tour of the pages (login, profile, settings) with no connection to the problem.
- "This part is still in progress" in the middle of the main flow.
- The problem in the README is about one thing, the app does another, and nobody mentions the change.
- `fetch("http://localhost:5173/api/...")` in the front-end, or a connection string with a password in `appsettings.json`.

## Common mistakes

- Defining the problem too broadly ("people are bored") so nothing can show it solved. Narrow it: who, when, what goes wrong.
- Spending the demo on features that are technically interesting but don't touch the problem.
- Forgetting the "after": show the result the user cares about (the session is booked, the game is won, the order arrived), not just the form being submitted.

## Questions you may be asked

- What was the original problem? Did it change? Why?
- Which part of the problem is still not solved?
- How would you know whether the app actually solves it for real users? What would you measure? (This connects to your metrics, requirement 8.)
- Where does this setting come from when the app runs on another machine?

## Further reading

- [Theory lecture 12: Deployment - Configuration](https://github.com/smagurauskas/software-engineering/blob/main/12-deployment.qmd)
- [StudySpot WALKTHROUGH-13, part 1](https://github.com/niku-live/teaching-university-psi-2026-playground/blob/main/WALKTHROUGH-13.md) - typed options that fail fast.
