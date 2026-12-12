# Deadline 3 - Examples and Explanations

Longer good/bad examples for each requirement of the [Deadline 3 checklist](../checklist.qmd). Read the checklist first; come here when you want the *why*. The pitch itself is covered in the [presentation guide](../presentation-guide.md).

> ⚠️ Examples are for learning. Some show deliberately bad code. Do not copy them into your project without understanding them.

| # | Requirement | Page |
|---|-------------|------|
| 1 | A short video (4 to 6 minutes) shows how the application works | [01-video.md](01-video.md) |
| 2 | The application is in a stable state | [02-stable-application.md](02-stable-application.md) |
| 3 | The value proposition can be clearly articulated | [03-value-proposition.md](03-value-proposition.md) |
| 4 | The application is shown to solve the problem you defined | [04-solves-the-problem.md](04-solves-the-problem.md) |
| 5 | Unit and integration test coverage is at least 80%, with unit, integration and front-end tests | [05-tests-and-coverage.md](05-tests-and-coverage.md) |
| 6 | Entity Framework migrations are used and run automatically | [06-migrations-run-automatically.md](06-migrations-run-automatically.md) |
| 7 | A CI pipeline gates every pull request: tests + at least one extra gate | [07-ci-pipeline.md](07-ci-pipeline.md) |
| 8 | Live metrics or monitoring of health and performance | [08-metrics-and-monitoring.md](08-metrics-and-monitoring.md) |
| 9 | Pull requests and reviews | [09-pull-requests-and-reviews.md](09-pull-requests-and-reviews.md) |
| 10 | Uniform coding style | [10-coding-style.md](10-coding-style.md) |
| SOLID | SOLID principles (no separate requirement, but violations cost points) | [solid.md](solid.md) |
| Bonus 1 | Hosted and reachable through a public domain name | [bonus-1-hosting.md](bonus-1-hosting.md) |
| Bonus 2 | An observability tool with meaningful dashboards and alerts | [bonus-2-observability.md](bonus-2-observability.md) |
| Bonus 3-8 | Extras: E2E UI tests, load testing, security hardening, accessibility, localization, PWA | [bonus-extras.md](bonus-extras.md) |

Many good examples come from the real StudySpot code in the [playground repository](https://github.com/niku-live/teaching-university-psi-2026-playground): CI, health checks, typed options and migrations at startup from [Lecture 13](../../../Lecture13/README.md), the analyzers from [Lecture 10](../../../Lecture10/README.md), and the error handling from [Lectures 9](../../../Lecture09/README.md) and [11](../../../Lecture11/README.md). StudySpot doesn't export metrics, so the metrics examples follow [theory lecture 13](https://github.com/smagurauskas/software-engineering/blob/main/13-monitoring.qmd) and are illustrations in StudySpot's domain.

Each page follows the same structure: what the requirement means, good examples, bad examples, common mistakes, questions you may be asked, and links for further reading.
