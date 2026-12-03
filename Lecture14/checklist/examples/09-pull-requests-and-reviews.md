# 9. Pull requests and reviews

[← Checklist](../checklist.qmd) · [Index](README.md)

## What it means

The same requirement as Deadlines 1 and 2, counted again for the work **since Deadline 2** (from 2026-11-26):

- **All** changes reach `main` through pull requests - no direct pushes, even for small fixes.
- Every PR has a **description**: what changed and why.
- **Every** team member authored at least **3 merged PRs** and reviewed at least **3** PRs written by teammates since Deadline 2.
- A review counts only with **meaningful comments and discussion**. "LGTM" does not count. At least some comments should lead to changes.

The full explanation, with good and bad PR descriptions and review comments, is on the [Deadline 1 page](../../../Lecture05/checklist/examples/10-pull-requests-and-reviews.md).

## What's new for Deadline 3

- **Plan it now.** With three weeks left, 3 PRs + 3 reviews per member means a team of five needs about 15 merged PRs. Split the remaining work into small PRs, one per member: the CI workflow, the migration at startup, health checks, metrics, tests for each low-coverage area, UI polish, the README and video link.
- **CI is part of the review.** A reviewer doesn't approve a red PR. With the checks required (requirement 7), GitHub won't merge it anyway.
- **Turn on "Require a pull request before merging"** in the same ruleset as the required checks: then direct pushes to `main` aren't possible at all.
- **Review the new kinds of code**: a workflow file, a `Dockerfile`, metric names and tags, health checks.

## ✅ Good review comments for this deadline's topics

```text
"This workflow runs only on push to main - add pull_request, or it never gates anything."
"The test step has `|| true`, so a failing test still makes the job green."
"The connection string with the password is in appsettings.json - move it to user secrets / an environment variable."
"This counter has the user's email as a tag: every user becomes a separate time series. Course would be enough."
"The database check is in /health/live - if the DB blips, the platform restarts every instance. It belongs in ready."
"Where's the test for the 'session full' case? That's the branch coverage is missing here."
```

## ❌ Bad

```text
"LGTM" on a PR that adds the whole CI pipeline.
Ten PRs from one member in the last two days before the deadline, each approved within a minute.
A member whose 3 "reviews" are all approvals with no comments.
```

## Questions you may be asked

- Open one of your PRs since Deadline 2 and explain what it does and why.
- Show a review comment you wrote that led to a change.
- Show the ruleset: can anyone push to `main` directly?

## Further reading

- [Deadline 1: pull requests and reviews](../../../Lecture05/checklist/examples/10-pull-requests-and-reviews.md)
- [Deadline 2: pull requests and reviews](../../../Lecture09/checklist/examples/08-pull-requests-and-reviews.md)
- [Theory lecture 1: Pull requests](https://github.com/smagurauskas/software-engineering/blob/main/01-pull-requests.qmd)
