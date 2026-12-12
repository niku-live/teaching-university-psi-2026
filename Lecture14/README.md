# Lecture 14

## What was discussed

We went through the whole [Deadline 3 checklist](checklist/checklist.qmd):

- All 10 requirements, what is checked for each, and what every team member must be able to explain. This time every requirement is mandatory.
- The test rules: at least 80% coverage for back-end and front-end together (the lower of line and branch coverage counts), and the test mix (unit and integration tests each at least 25% of back-end tests, front-end tests at least 15% of all tests).
- The video (4-6 minutes, YouTube link only) and the final presentation: a pitch of about 10 minutes with slides, then questions.
- SOLID and the other common problems that cost points.
- The bonus: hosting, observability and the extras (up to 0.5, only if every requirement is met).

## Deadline 3 Review Checklist and Final Presentation

This lecture prepares you for **Lab Assignment #3 (Deadline 3)**: **2026-12-23 20:00 (Vilnius time)**, maximum **2.0** points, plus up to **0.5** bonus points. It covers material from lectures 11-14, and everything from Deadlines 1 and 2 must still be in place. Deadline 3 is also the **last lecture of the course**: every team gives its final presentation that day.

There's no new StudySpot code this week: the whole lecture goes through the requirements one by one, and what the final presentation should look like.

- [**Checklist**](checklist/checklist.qmd) - every requirement, what is checked, what every team member must be able to explain, a short good/bad example for each, the bonus, and the most common problems that cost points. Render or preview it with `quarto preview checklist/checklist.qmd` (see the main [README](../README.md) for Quarto setup).
- [**Final presentation guide**](checklist/presentation-guide.md) - the pitch format, a structure with timings, the live demo, questions you can expect, and a checklist for the day.
- [**Detailed examples**](checklist/examples/README.md) - one page per requirement with more good/bad examples, common mistakes, and questions you may be asked:
  1. [A short video (4 to 6 minutes) shows how the application works](checklist/examples/01-video.md)
  2. [The application is in a stable state](checklist/examples/02-stable-application.md)
  3. [The value proposition can be clearly articulated](checklist/examples/03-value-proposition.md)
  4. [The application is shown to solve the problem you defined](checklist/examples/04-solves-the-problem.md)
  5. [Unit and integration test coverage is at least 80%, with unit, integration and front-end tests](checklist/examples/05-tests-and-coverage.md)
  6. [Entity Framework migrations are used and run automatically](checklist/examples/06-migrations-run-automatically.md)
  7. [A CI pipeline gates every pull request: tests + at least one extra gate](checklist/examples/07-ci-pipeline.md)
  8. [Live metrics or monitoring of health and performance](checklist/examples/08-metrics-and-monitoring.md)
  9. [Pull requests and reviews](checklist/examples/09-pull-requests-and-reviews.md)
  10. [Uniform coding style](checklist/examples/10-coding-style.md)
  - Bonus: [hosted on a public domain](checklist/examples/bonus-1-hosting.md), [an observability tool with dashboards and alerts](checklist/examples/bonus-2-observability.md), and [six extras](checklist/examples/bonus-extras.md) (E2E UI tests, load testing, security hardening, accessibility, localization, PWA)

The engineering requirements (CI, migrations at startup, health checks) are already built into StudySpot in the [Lecture 13 self-study](../Lecture13/README.md) - its [WALKTHROUGH-13.md](https://github.com/niku-live/teaching-university-psi-2026-playground/blob/main/WALKTHROUGH-13.md) ends with a "For Your Project" list for Deadline 3. Metrics and monitoring follow [theory lecture 13](https://github.com/smagurauskas/software-engineering/blob/main/13-monitoring.qmd).

## Questions

Questions about Deadline 3 go to the course channel in **Microsoft Teams**, the main communication channel for the course.

## Homework

No homework this week. Use the time to finish your project for Deadline 3 (2026-12-23), going through the [checklist](checklist/checklist.qmd) and the [final presentation guide](checklist/presentation-guide.md).
