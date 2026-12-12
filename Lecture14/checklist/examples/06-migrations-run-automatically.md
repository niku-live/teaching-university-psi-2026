# 6. Entity Framework migrations are used and run automatically

[← Checklist](../checklist.qmd) · [Index](README.md)

## What it means

Two parts:

1. **Migrations are used.** The database schema comes only from EF Core migrations committed to the repository - the same as Deadline 2. No `EnsureCreated()`, no tables created by hand, no "here's the SQL script".
2. **They run automatically.** Nobody has to remember to run `dotnet ef database update`. Start the app (or deploy it) against an empty database, and the schema is created; start the new version against an old database, and it's upgraded.

There are two reasonable ways to do part 2, both from [theory lecture 12](https://github.com/smagurauskas/software-engineering/blob/main/12-deployment.qmd):

| | Migrate at startup | A separate migration step |
|---|---|---|
| How | `Database.MigrateAsync()` in `Program.cs` or a hosted service, before the app serves requests | A migration bundle (`dotnet ef migrations bundle`) or `dotnet ef database update` run once by the deployment, before the new version starts |
| Good for | One instance, student projects, development | Several instances, production |
| Watch out | Several instances starting at once all try to migrate; the app's database user needs permission to change the schema | One more step in the pipeline to keep working |

Either is fine for Deadline 3 - pick one and be able to explain why.

## ✅ Good

**At startup, switched on by configuration** (StudySpot, Lecture 13)

```csharp
// Program.cs - before app.Run(), so the schema is ready before the first request.
if (app.Services.GetRequiredService<IOptions<DatabaseOptions>>().Value.MigrateOnStartup)
{
    using var scope = app.Services.CreateScope();
    await scope.ServiceProvider.GetRequiredService<StudySpotDbContext>().Database.MigrateAsync();
}
```

```json
// appsettings.Development.json - on for development; the deployment sets Database__MigrateOnStartup itself.
{ "Database": { "MigrateOnStartup": true } }
```

Why a setting rather than `if (app.Environment.IsDevelopment())`: the environment name says *where* the app runs, not *what it should do*. A setting lets the hosted version migrate at startup too, or lets a deployment with a separate migration step turn it off.

**As a separate step** (a sketch)

```bash
dotnet ef migrations bundle --project YourApp.Api -o efbundle
./efbundle --connection "$CONNECTION_STRING"   # run once by the deployment, then start the app
```

**A test that catches a forgotten migration** (Lecture 9): changing the model without adding a migration fails the build in CI.

```csharp
[Fact]
public void Model_HasNoPendingChanges() => Assert.False(_db.Database.HasPendingModelChanges());
```

**Meaningful names**: `AddSessionCapacity`, `AddUserEmailIndex`, `RenameTitleToTopic`.

## ❌ Bad

```csharp
// Skips migrations completely: the schema is made from the current model, and the next
// migration you add fails because the tables already exist.
db.Database.EnsureCreated();

// Deletes everyone's data on every start.
db.Database.EnsureDeleted();
db.Database.Migrate();
```

- "Before starting, run `dotnet ef database update`" as the only way to get a schema.
- Migrations named `Migration1`, `Update`, `Fix2`.
- Migrations edited after they were merged and applied somewhere else.
- One huge `Initial` migration recreated every time the model changes (the history is lost, and so is everyone's data).

## Common mistakes

- Migrating synchronously (`Migrate()`) inside a request, or on every request.
- Seed data that is inserted again on every start, so there are duplicates. Use `HasData` (applied by migrations) or check before inserting.
- Integration tests that use `EnsureCreated()` while the app uses migrations - the tests don't test the real schema. Let the test factory run the migrations too.
- Two PRs adding migrations at the same time: both change the model snapshot. The second one merges `main`, removes its migration and adds it again.

## Questions you may be asked

- Delete the database file (or start a fresh container). What happens when the app starts?
- Which approach did you choose, migrate at startup or a separate step? Why? What would change with three instances?
- Add a migration on-site for a new property. What SQL will it run?
- How does a test catch a forgotten migration?

## Further reading

- [Theory lecture 12: Deployment - Startup work: migrations](https://github.com/smagurauskas/software-engineering/blob/main/12-deployment.qmd)
- [StudySpot WALKTHROUGH-13, part 1](https://github.com/niku-live/teaching-university-psi-2026-playground/blob/main/WALKTHROUGH-13.md) - migrations switched on by a setting.
- [Applying migrations](https://learn.microsoft.com/en-us/ef/core/managing-schemas/migrations/applying) (Microsoft Learn) - SQL scripts, bundles and runtime migration compared.
