# 10. Uniform coding style

[← Checklist](../checklist.qmd) · [Index](README.md)

## What it means

The same requirement as Deadlines 1 and 2: one consistent style across the whole project. The full explanation is on the [Deadline 1 page](../../../Lecture05/checklist/examples/11-coding-style.md), and [Lecture 10](../../../Lecture10/README.md) showed how to make the build check it.

For Deadline 3 the expectation is that the style is **enforced by tooling**, not by hoping: an `.editorconfig` that `dotnet format` and the analyzers use, and a formatter or linter for the front-end. The natural place to enforce it is **CI** - which is also the easiest extra gate for [requirement 7](07-ci-pipeline.md).

## ✅ Good

**The rules in one file, checked by the build** (StudySpot, Lecture 10)

```xml
<!-- Directory.Build.props: applies to every project below it -->
<PropertyGroup>
  <AnalysisLevel>latest-recommended</AnalysisLevel>
  <EnforceCodeStyleInBuild>true</EnforceCodeStyleInBuild>   <!-- .editorconfig rules checked by dotnet build -->
  <TreatWarningsAsErrors>true</TreatWarningsAsErrors>
</PropertyGroup>
```

**Or a format check in CI**

```yaml
- run: dotnet format --verify-no-changes
- run: npx prettier --check src     # in the front-end folder
```

**New code follows it too**: the workflow files, the metrics class, the tests written for 80%.

## ❌ Bad

- An `.editorconfig` that exists but nothing checks, so half the files follow it.
- Three naming styles for private fields (`_name`, `m_name`, `name`) depending on who wrote the file.
- Formatting the whole repository in one huge PR the night before the deadline, with conflicts in every open PR. Do it early, alone, in one PR, and tell the team.

## Questions you may be asked

- Where are your style rules written down? How are they enforced?
- Run the formatter on-site: does anything change?
- Which job in your pipeline would fail if I broke the style?

## Further reading

- [Deadline 1: coding style](../../../Lecture05/checklist/examples/11-coding-style.md) and [Deadline 2: coding style](../../../Lecture09/checklist/examples/09-coding-style.md)
- [Lecture 10: code quality checked by the build](../../../Lecture10/README.md)
