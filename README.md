# Code Examples for Software Development I Course

## Introduction

This repository contains code examples and documentation you will see during practice lectures (2026 Fall).

All examples are provided as-is and are intended only for learning purposes. Some examples are designed to display "bad code" or "bad practices", while others might be correct but provide overly simplified solutions. 

⚠️ **Important**: **Never** use the provided examples as production-ready code, as they are not intended for production use.

## Repository Structure

This repository contains a separate folder for each practice lecture (e.g., "Lecture01" for the first lecture).

Each practice lecture folder contains one or more subfolders for the topics that were discussed during that session.

## Getting Started

### File Formats & Tools

#### Quarto Files (*.qmd)
Many examples are provided as `*.qmd` files - [Quarto](https://quarto.org/) documents (plain markdown with executable code blocks). Polyglot Notebooks (`*.dib`/`*.ipynb`) were deprecated by Microsoft in 2026, so examples previously authored as notebooks now use this format instead.

**Requirements**: 
- [Quarto CLI](https://quarto.org/docs/get-started/) - renders pages and slides
- Visual Studio Code with the [Quarto extension](https://marketplace.visualstudio.com/items?itemName=quarto.quarto)

Live-reloading preview of a `.qmd` file while editing:

```
quarto preview <file>.qmd
```

#### LINQ Files (*.linq)
LINQ examples are provided as `*.linq` files for use with LINQPad.

**Requirements**: 
- [LINQPad tool](https://www.linqpad.net/Download.aspx) - for creating, testing, and running LINQ queries

#### HTTP Request Files (*.http)
Some lectures include `*.http` files - plain-text HTTP request definitions (`###`-separated requests) used to test REST APIs directly, without typing curl commands or clicking through a separate app by hand.

**Requirements**:
- Visual Studio Code with the [REST Client extension](https://marketplace.visualstudio.com/items?itemName=humao.rest-client) - adds a "Send Request" link above each request in a `.http` file; the response opens in a side panel.
- Visual Studio 2022 (17.6+) and JetBrains Rider both have built-in equivalents (Visual Studio's own `.http` editor with Endpoints Explorer; Rider's bundled HTTP Client), so no extension is required with either.

**Alternative**: [Postman](https://www.postman.com/downloads/) is a popular standalone GUI app for testing APIs - request collections, environments, and a full request-builder interface, at the cost of a separate app instead of living in your editor next to the code. `.http` files stay in plain text and version-controlled alongside your project; if your team prefers Postman instead, its collections can be exported/imported to share with teammates the same way.

#### Visual Studio Solutions (*.sln)
All code examples provided as Visual Studio solutions were tested and compiled using **Visual Studio 2022** with the following workloads:

![VS Workloads](images/vs_install.png)

**Alternative**: All examples should work with **Visual Studio Code** if you install:
- [C# extension](https://marketplace.visualstudio.com/items?itemName=ms-dotnettools.csharp)
- [C# Dev Kit extension](https://marketplace.visualstudio.com/items?itemName=ms-dotnettools.csdevkit)

The examples can also be opened and run using [JetBrains Rider](https://www.jetbrains.com/rider/).

## Project Ideas

For team project inspiration, see [PROGRAMS.md](Lecture00/PROGRAMS.md) which contains project ideas and information about the current and previous year's themes.

## Theory Lecture Materials

📖 **Theory Slides**: Access slides from theory lectures at [software-engineering repository](https://github.com/smagurauskas/software-engineering/tree/main)

## Demo Project

🚀 **Live Demonstrations**: Follow along with language features and development practices using the [PSI2026-Playground repository](https://github.com/niku-live/teaching-university-psi-2026-playground)

This repository contains code examples that will be used during lectures to demonstrate various programming concepts, language features, and development techniques.

## Lectures

- [Lecture 00](Lecture00/README.md) - Course Introduction, Teams & Evaluation Process
- [Lecture 01](Lecture01/README.md) - Reviewing Theory Lecture 1 (.NET/C# Fundamentals & Pull Requests), Turning Your Template Into a Product
- [Lecture 02](Lecture02/README.md) - Reviewing Theory Lecture 2 (Web Services & ASP.NET APIs), Continuing StudySpot
- [Lecture 03](Lecture03/README.md) - Reviewing Theory Lecture 3 (Web UI & Agile), Validating StudySpot
- [Lecture 04](Lecture04/README.md) - Reviewing Theory Lecture 4 (C# Basics, SOLID & Time), C# Language Features and a Real Timezone Bug (not delivered live due to low attendance - published for self-study)
- [Lecture 05](Lecture05/README.md) - Deadline 1 (Lab Assignment #1) review checklist and detailed examples
- [Lecture 06](Lecture06/README.md) - SOLID in Practice: a service, a repository and Dependency Injection for StudySpot (next week is Deadline 1)
- [Lecture 07](Lecture07/README.md) - Deadline 1 (Lab Assignment #1) presentations
- [Lecture 08](Lecture08/README.md) - Automated tests (unit, integration, frontend, coverage), then async/await and cancellation for StudySpot (start of Lab Assignment #2)
- [Lecture 09](Lecture09/README.md) - Deadline 2 review checklist; optional home review: a real database with Entity Framework Core (SQLite), concurrency conflicts, a custom exception and a global exception handler for StudySpot
- [Lecture 10](Lecture10/README.md) - Optional reading: code quality checked by the build (analyzers, `.editorconfig`, mutation testing), then request/response DTOs, a generic cache and a shared memory scenario with `ConcurrentDictionary` for StudySpot
- [Lecture 11](Lecture11/README.md) - Optional reading: Deadline 2 readiness: where each requirement lives in StudySpot, then UI/UX in practice: seven independent fixes to the sessions page (loading states, errors per cause, focus, a clear ending, empty states)
- [Lecture 12](Lecture12/README.md) - Deadline 2 (Lab Assignment #2) presentations
- [Lecture 13](Lecture13/README.md) - Self-study (no live lecture): ready to deploy - typed options that fail fast, live and ready health checks, CI with GitHub Actions, and a container image for StudySpot
- [Lecture 14](Lecture14/README.md) - Deadline 3 (Lab Assignment #3) review checklist, the final presentation guide and detailed examples
- [Lecture 15](Lecture15/README.md) - Live metrics with OpenTelemetry, StudySpot's own metrics recorded by a decorator, and the layers kept by architecture tests (next is the final presentation on 2026-12-23, the last lecture of the course)
