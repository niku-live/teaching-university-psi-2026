# Bonus 3-8: extra bonus items

[← Checklist](../checklist.qmd) · [Index](README.md)

> ⚠️ Bonus points only count when **all** the normal requirements are met. All bonus points together, including hosting and observability, are capped at **0.5**.

These extras reward work **beyond** the requirements. They are meant to be hard: the easy part of each one (a login page, a few `aria-` attributes, a layout that fits a phone) is something most projects already have, and doesn't count on its own. Pick one or two and do them properly rather than starting all six. 👥 Every member must be able to explain whatever you claim.

## 3. End-to-end UI tests (up to 0.2)

**What it takes:** a real browser (Playwright, or similar) clicks through your **main user flow** against the running app - front-end, API and database together - and the tests run **in CI on every pull request**.

- ✅ A test that signs up, creates something, sees it in the list, and checks the result the user sees.
- ❌ One test that opens the home page and checks the title. Tests that only run on one laptop.
- Tip: the Playwright test runner (`npm init playwright@latest`) can start your app before the tests (`webServer` in `playwright.config`), and has a ready GitHub Actions setup.

## 4. Load or performance testing (up to 0.2)

**What it takes:** a load test against your API (k6, NBomber, or similar) with **documented results** (requests per second, p95 response time, errors), **and** one bottleneck you found, fixed and measured again - before and after.

- ✅ "At 50 users, `GET /api/games` had p95 = 1.8 s because of an N+1 query. With `Include` it's 120 ms." With the script in the repository and the numbers in the README.
- ❌ A load test run once with no conclusion, or a screenshot without the script.
- Your metrics from requirement 8 should show the same load while the test runs.

## 5. Security hardening (up to 0.2)

**What it takes:** login alone doesn't count. You need:

- **Roles enforced on the API**: `[Authorize(Roles = "Admin")]` or policies, and integration tests proving that a user without the role gets **403** and an anonymous user **401**. Hiding a button in the UI isn't authorization.
- Plus at least **two** of:
  - **rate limiting** (`AddRateLimiter`) on the endpoints that need it (login, expensive operations), with the 429 handled in the UI;
  - **security headers**: `Content-Security-Policy`, `Strict-Transport-Security`, `X-Content-Type-Options`, ...;
  - **automated dependency scanning**: Dependabot (or similar) enabled, and its pull requests actually handled.

## 6. Accessibility (up to 0.1)

**What it takes:** an automated accessibility check (axe - for example `jest-axe` in your component tests, or `@axe-core/playwright` in end-to-end tests) runs in your tests or CI with **no violations**, **and** you show the main flow live **using only the keyboard**: visible focus, logical tab order, dialogs that trap and return focus, errors announced.

- ❌ `aria-` attributes added here and there, or a one-off Lighthouse screenshot.
- See [Lecture 11](../../../Lecture11/README.md) for focus handling and errors per cause.

## 7. Localization (up to 0.1)

**What it takes:** the user can switch the UI between **Lithuanian and English**, every visible text is translated (including error messages from the API), and **dates and numbers** are formatted for the chosen language (`Intl.DateTimeFormat`, `Intl.NumberFormat`, or `CultureInfo` on the server).

- ❌ Half the screens translated, or translations hardcoded in `if (lang === "lt")` everywhere. Use a library (react-i18next, or similar) or resource files.

## 8. Progressive Web App (up to 0.1)

**What it takes:** the app is **installable** (a web app manifest and a registered service worker - Lighthouse lists it as installable), and its **key screens work offline**: cached data is shown, and actions that need the server say so clearly instead of failing silently.

- ❌ A responsive layout alone, or the project template's service worker left unregistered.

## Questions you may be asked

- Show the extra working, live.
- Who on the team built it? Now let someone else explain it.
- What did you learn from it that changed the app (the bottleneck, the accessibility issue, the security hole)?
