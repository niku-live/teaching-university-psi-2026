# Lecture 15

## What was discussed

_TBD - to be filled in after the lecture_

## Step-by-Step Tutorial: See It Running, Keep Its Shape - Metrics, a Decorator, and Architecture Tests

This lecture takes two theory lectures to StudySpot:

- [Theory lecture 13, monitoring](https://github.com/smagurauskas/software-engineering/blob/main/13-monitoring.qmd): metrics with OpenTelemetry. It's [requirement 8 of the Deadline 3 checklist](../Lecture14/checklist/examples/08-metrics-and-monitoring.md): health checks **and** performance metrics you can show changing live, with a custom metric strongly recommended.
- [Theory lecture 14, architecture and design patterns](https://github.com/smagurauskas/software-engineering/blob/main/14-architecture.qmd): the Decorator pattern, and a layered architecture whose rules are kept by tests.

**The three parts are independent**: each one starts from the Lecture 13 code and adds its own test file, so you can do them in any order or skip any of them.

**Stage 1 - See it running**

1. **Request metrics with OpenTelemetry.** ASP.NET Core already measures every request, and .NET measures its own memory, garbage collection and thread pool. Three packages and a few lines in `Program.cs` collect both and show them at `GET /metrics`, in the format Prometheus reads. Send a request, refresh `/metrics`, and the number moves.
2. **Our own metric, recorded by a decorator.** A counter (`studyspot.sessions.created`) and a histogram (`studyspot.database.duration`) from StudySpot's own domain. They're recorded by `MeteredStudySessionRepository`, a **decorator**: it implements the same interface as the EF repository, wraps it, and adds the measuring, so neither the repository nor the service changes. It sits under the caching decorator from Lecture 10, and `/metrics` shows the two working together. Unit tests read the metrics with `MetricCollector`.

**Stage 2 - Keep its shape**

3. **The layers, checked by tests** (optional). Controllers → services → repositories → data, written down as [NetArchTest](https://github.com/BenMorris/NetArchTest) tests (the same tool as theory lecture 14). A controller that takes a shortcut to the database still builds, but a test now fails and names it.

The walkthrough ends with a "For Your Project" list for Deadline 3.

Reference Guide: [PSI 2026 Playground PR #24](https://github.com/niku-live/teaching-university-psi-2026-playground/pull/24) (`lectures/15-draft` &rarr; `lectures/15`) has the end result, one commit per part in its Commits tab. Start with [WALKTHROUGH-15.md](https://github.com/niku-live/teaching-university-psi-2026-playground/blob/lectures/15-draft/WALKTHROUGH-15.md) for the exact step-by-step. It assumes a project at the state of [WALKTHROUGH-13.md](https://github.com/niku-live/teaching-university-psi-2026-playground/blob/main/WALKTHROUGH-13.md). See [WALKTHROUGHS.md](https://github.com/niku-live/teaching-university-psi-2026-playground/blob/lectures/15-draft/WALKTHROUGHS.md) for the full index.

## Deadline 3 Is Next Week

Deadline 3 (Lab Assignment #3) is **2026-12-23 20:00 (Vilnius time)**, and that day is the last lecture of the course, with every team's final presentation. Everything you need is in the [Lecture 14 checklist](../Lecture14/checklist/checklist.qmd) and the [final presentation guide](../Lecture14/checklist/presentation-guide.md).

## Questions

Questions go to the course channel in **Microsoft Teams**, the main communication channel for the course.

## Homework

TBD
