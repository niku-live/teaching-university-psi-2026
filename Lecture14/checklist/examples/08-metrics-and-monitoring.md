# 8. The application provides live metrics or monitoring of its health and performance

[← Checklist](../checklist.qmd) · [Index](README.md)

## What it means

While the app runs, someone who isn't looking at your code should be able to answer: **Is it up? Is it healthy? Is it fast? Is it failing? Is anyone using it?** That takes three things, all from [theory lecture 13](https://github.com/smagurauskas/software-engineering/blob/main/13-monitoring.qmd) and [Lecture 13's self-study](../../../Lecture13/README.md):

| | Answers | How |
|---|---|---|
| **Health checks** | Is it up? Can it reach the database? | `/health/live` and `/health/ready` (ASP.NET Core health checks) |
| **Metrics** | How many requests, how fast, how many errors? What are users doing? | OpenTelemetry metrics, exposed at `/metrics` for Prometheus or sent to a monitoring tool |
| **Logs** | What happened, and why did it fail? | `ILogger` with the right levels |

What we check: a health check endpoint **and** performance metrics (request count, duration, errors) that you can show **changing live**. At least one **custom metric** from your own domain is strongly recommended: it's the part that shows you understood metrics, not only copied a setup.

The three kinds of metric:

- **Counter** - only goes up: requests served, games started, orders placed.
- **Gauge** (or up-down counter) - a value right now: players online, items in a queue.
- **Histogram** - a distribution: request duration, game length. Gives you averages and percentiles (p95).

## ✅ Good

**Health checks** (StudySpot, Lecture 13, shortened)

```csharp
builder.Services.AddHealthChecks()
    .AddDbContextCheck<StudySpotDbContext>(tags: ["ready"]);

app.MapHealthChecks("/health/live", new() { Predicate = _ => false });                        // the process runs
app.MapHealthChecks("/health/ready", new() { Predicate = check => check.Tags.Contains("ready") }); // and the database answers
```

**Standard metrics + Prometheus endpoint** (theory lecture 13)

```bash
dotnet add package OpenTelemetry.Extensions.Hosting
dotnet add package OpenTelemetry.Instrumentation.AspNetCore
dotnet add package OpenTelemetry.Instrumentation.Runtime
dotnet add package OpenTelemetry.Exporter.Prometheus.AspNetCore --prerelease   # still a beta package
```

```csharp
builder.Services.AddOpenTelemetry()
    .ConfigureResource(resource => resource.AddService("studyspot-api"))
    .WithMetrics(metrics => metrics
        .AddAspNetCoreInstrumentation()     // http.server.request.duration: count, duration, status codes
        .AddRuntimeInstrumentation()        // GC, thread pool, memory
        .AddMeter(StudySpotMetrics.MeterName)
        .AddPrometheusExporter());

app.MapPrometheusScrapingEndpoint();       // GET /metrics
```

**A custom metric from your domain** (an illustration in StudySpot's domain)

```csharp
public sealed class StudySpotMetrics
{
    public const string MeterName = "StudySpot";

    public StudySpotMetrics(IMeterFactory meterFactory)
    {
        var meter = meterFactory.Create(MeterName);
        SessionsJoined = meter.CreateCounter<long>("studyspot.sessions.joined", description: "Students who joined a session");
    }

    public Counter<long> SessionsJoined { get; }
}

// Program.cs
builder.Services.AddSingleton<StudySpotMetrics>();

// In the service, after the join is saved:
metrics.SessionsJoined.Add(1, new KeyValuePair<string, object?>("course", session.Course));
```

`IMeterFactory` comes from DI in ASP.NET Core, so the metric can be tested: `MetricCollector<long>` (package `Microsoft.Extensions.Diagnostics.Testing`) records what was added, and a unit test can assert that joining a session adds 1.

**Logs with levels and structure**

```csharp
logger.LogInformation("Student {StudentId} joined session {SessionId}", studentId, sessionId);
logger.LogWarning("Session {SessionId} is full, join refused", sessionId);
logger.LogError(ex, "Saving session {SessionId} failed", sessionId);
```

**Show it live**: open `/metrics` (or your dashboard), do something in the app, refresh, and point at the number that moved.

## ❌ Bad

```csharp
// "Monitoring" that always says OK, even with the database down.
app.MapGet("/ping", () => "OK");

// Logs nobody can filter or search, mixed into stdout.
Console.WriteLine("joined " + sessionId);

// A metric named after the code, not the domain, with a new tag value for every user
// (every distinct tag value is a separate time series: thousands of users = thousands of series).
_counter.Add(1, new("user", userEmail));
```

- A Grafana screenshot in the slides, but the app itself exports nothing.
- Health checks that put the database in the **live** check: a short database outage then makes the platform restart every instance.
- Logging passwords, tokens or personal data.

## Common mistakes

- Copying the OpenTelemetry setup without being able to say what any of the metrics mean.
- Only health checks, no metrics - or only metrics, no health checks. The requirement asks for both health **and** performance.
- `/metrics` open to the whole internet when hosted. Fine for the course, but know that it is, and say how you'd restrict it.
- Creating a new `Meter` or `Counter` per request instead of once (a singleton or `IMeterFactory`).

## Questions you may be asked

- Open `/metrics` (or the dashboard). What does this number mean? Make it change.
- Counter vs gauge vs histogram: which is each of your metrics, and why?
- Where in the code is your custom metric recorded? Why there?
- Live vs ready: what does each check, and what would a platform do when each one fails?
- The app is slow for users. Which metric or log would you look at first?

## Further reading

- [Theory lecture 13: Monitoring](https://github.com/smagurauskas/software-engineering/blob/main/13-monitoring.qmd) - logging, metrics, and a full Grafana + Prometheus + Loki example (that's [Bonus 2](bonus-2-observability.md)).
- [StudySpot WALKTHROUGH-15](https://github.com/niku-live/teaching-university-psi-2026-playground/blob/lectures/15-draft/WALKTHROUGH-15.md) ([Lecture 15](../../../Lecture15/README.md)) - OpenTelemetry request metrics at `/metrics`, and a custom counter and histogram recorded by a decorator, with tests.
- [StudySpot WALKTHROUGH-13, part 2](https://github.com/niku-live/teaching-university-psi-2026-playground/blob/main/WALKTHROUGH-13.md) - live and ready health checks, with tests.
- [ASP.NET Core metrics](https://learn.microsoft.com/en-us/aspnet/core/log-mon/metrics/metrics) and [Creating metrics](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/metrics-instrumentation) (Microsoft Learn)
