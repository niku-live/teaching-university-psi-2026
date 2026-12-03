# 7. A CI pipeline gates every pull request: tests + at least one extra gate

[← Checklist](../checklist.qmd) · [Index](README.md)

## What it means

Three words in the requirement do the work:

- **Pipeline**: a workflow (GitHub Actions, or similar) that builds your project on a clean machine and runs your **automated tests** on every pull request.
- **Extra gate**: at least one more check that **isn't tests** and fails the pipeline when something is wrong. Common choices:
  - a **format check**: `dotnet format --verify-no-changes`, `npx prettier --check .`
  - **analyzers** with warnings as errors (`TreatWarningsAsErrors`, `EnforceCodeStyleInBuild`), so the build itself checks the coding standard
  - a **front-end lint or production build**: `npm run lint`, `npm run build`
  - a **coverage threshold**: fail below 80%
  - a **container build and smoke test**: the image starts and answers `/health/ready`
  - a **vulnerability check**: `dotnet list package --vulnerable` failing on high-severity packages
- **Gates**: a red pipeline **blocks** the merge. That's a repository setting: a branch ruleset (or branch protection rule) on `main` with **Require status checks to pass**, listing your jobs. Without it, CI is only a report, and the requirement isn't met.

## ✅ Good

**A pipeline with tests and two extra gates** (StudySpot, Lecture 13, shortened)

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:

jobs:
  backend:
    runs-on: ubuntu-latest
    timeout-minutes: 10
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-dotnet@v4
        with:
          dotnet-version: "10.0.x"
      # Extra gate: the analyzers in Directory.Build.props turn warnings into errors,
      # so the build step also checks the coding standard.
      - run: dotnet build CoolApp.sln
      - run: dotnet test --solution CoolApp.sln --no-build

  frontend:
    runs-on: ubuntu-latest
    timeout-minutes: 10
    defaults:
      run:
        working-directory: CoolApp.Client
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: "22"
      - run: npm ci
      - run: npm test
      # Extra gate: the production build fails on errors the dev server lets through.
      - run: npm run build
```

**A format check as the extra gate** (if you don't use analyzers in the build)

```yaml
      - name: Check formatting
        run: dotnet format --verify-no-changes
```

**Make it a gate**: on GitHub, **Settings > Rules > Rulesets** (or **Settings > Branches**) > a rule for `main` > **Require a pull request before merging** and **Require status checks to pass** > add your jobs (`backend`, `frontend`). The checks appear in that list only after the workflow has run once. Turning on "require a pull request" also blocks direct pushes to `main` (requirement 9).

**Show it at the presentation**: one pull request's **Checks** tab, and the ruleset page.

## ❌ Bad

```yaml
# Runs only after the merge - nothing is gated.
on:
  push:
    branches: [main]

# Only builds; the tests and the extra gate are missing.
      - run: dotnet build

# Tests that "pass" because failures are ignored.
      - run: dotnet test || true
```

- A pipeline that's been red on `main` for a week, and everyone merges anyway ("it's just CI").
- Tests that need a database on a member's laptop, so the test step is commented out in CI.
- Admins bypassing the rule for every merge.

## Common mistakes

- Integration tests that need Docker (Testcontainers) on a runner without it. `ubuntu-latest` on GitHub has Docker; Windows and macOS runners don't. Or use SQLite for the integration tests.
- No `timeout-minutes`: a hanging test burns 6 hours of runner time.
- Front-end tests in watch mode (`npm test` with Create React App waits for input unless `CI=true`, which GitHub Actions sets for you - but not if you run it in some other way).
- Secrets (connection strings, API keys) written into the workflow file. Use repository secrets (`${{ secrets.NAME }}`), and only in the steps that need them.

## Questions you may be asked

- Open a pull request's checks. What does each job do? Which one is the extra gate?
- Show the branch protection / ruleset. What happens if a check fails?
- Your pipeline takes how long? What would you do if it took 20 minutes?
- What's the difference between CI and CD? Do you have CD? (If you deploy automatically, that's part of [Bonus 1](bonus-1-hosting.md).)

## Further reading

- [Theory lecture 12: Deployment - CI/CD](https://github.com/smagurauskas/software-engineering/blob/main/12-deployment.qmd)
- [StudySpot WALKTHROUGH-13, part 4](https://github.com/niku-live/teaching-university-psi-2026-playground/blob/main/WALKTHROUGH-13.md) - the pipeline above, step by step, and how to make the checks required.
- [About rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/about-rulesets) (GitHub Docs)
