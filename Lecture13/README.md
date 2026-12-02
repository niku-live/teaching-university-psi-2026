# Lecture 13

## What was discussed

There was no live practice lecture this week. The material below is published for **self-study**: about 30 minutes of reading, with a "Try it" check at the end of every part. It applies the [deployment theory lecture](https://github.com/smagurauskas/software-engineering/blob/main/12-deployment.qmd) (configuration, containers, CI/CD) to StudySpot, and part 4 is exactly what Lab Assignment #3 asks for: a CI pipeline that gates every pull request.

## Questions

Questions about this material go to the course channel in **Microsoft Teams**, the main communication channel for the course. Mention which part of WALKTHROUGH-13 the question is about.

## Self-Study: Ready to Deploy - Configuration, Health Checks, CI and a Container

Every part says why, shows the change, and ends with a check you can run. **Parts 1, 2 and 3 are independent**: each one starts from the Lecture 11 code and adds its own test file, so you can read them in any order or skip any of them.

**Stage 1 - Know how it starts** (nothing to install)

1. **Typed options that fail fast.** Settings move into a `DatabaseOptions` class validated with `ValidateOnStart`: a bad value (`CommandTimeoutSeconds = 0`) stops the application at startup with a clear message, instead of failing the first request that reads it. Whether to apply migrations on startup becomes a setting, not a check of the environment's name.
2. **Live and ready health checks.** `/health/live` answers whenever the process runs; `/health/ready` also checks the database. A database that is down makes the application *not ready*, but restarting it wouldn't help, so *live* stays green.
3. **Which configuration source wins** (optional). `appsettings.json` < `appsettings.{Environment}.json` < user secrets < environment variables < command-line arguments, proven by tests, and where secrets belong.

**Stage 2 - Ship it**

4. **Continuous integration with GitHub Actions.** `.github/workflows/ci.yml` builds and tests the API and the React client on every pull request. The tests are the first gate; the analyzers (warnings as errors) and the client's production build are extra gates. The walkthrough also shows how to make the checks *required*, so a red pull request can't be merged.
5. **A container image** (optional, needs Docker). A three-stage `Dockerfile`, `compose.yaml` configured with environment variables, SQLite in a volume, and a smoke test that CI runs on every pull request. A short note covers what hosting it would take (the Lab #3 bonus).

The walkthrough ends with a "For Your Project" list for Deadline 3.

Reference Guide: [PSI 2026 Playground PR #21](https://github.com/niku-live/teaching-university-psi-2026-playground/pull/21) (`lectures/13-draft` &rarr; `lectures/13`) has the end result, one commit per part in its Commits tab, and its **Checks** tab shows the pipeline from part 4 running. Start with [WALKTHROUGH-13.md](https://github.com/niku-live/teaching-university-psi-2026-playground/blob/lectures/13-draft/WALKTHROUGH-13.md) for the exact step-by-step. It assumes a project at the state of [WALKTHROUGH-10.md](https://github.com/niku-live/teaching-university-psi-2026-playground/blob/main/WALKTHROUGH-10.md) or [WALKTHROUGH-09.md](https://github.com/niku-live/teaching-university-psi-2026-playground/blob/main/WALKTHROUGH-09.md). See [WALKTHROUGHS.md](https://github.com/niku-live/teaching-university-psi-2026-playground/blob/lectures/13-draft/WALKTHROUGHS.md) for the full index.

## Homework

There's no homework for this lecture. For optional review, read [WALKTHROUGH-13.md](https://github.com/niku-live/teaching-university-psi-2026-playground/blob/lectures/13-draft/WALKTHROUGH-13.md). If you only have a few minutes, read part 4 (CI): Lab Assignment #3 requires a pipeline that gates every pull request, and it takes one file to start.
