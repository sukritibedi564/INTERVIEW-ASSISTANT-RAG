# Playwright

Playwright is a modern browser automation framework that supports Chromium, Firefox, and WebKit. It is popular for end-to-end testing because it has auto-waiting, fast execution, network control, tracing, and strong parallel support.

## Core Capabilities

Playwright supports:

- Browser automation across Chromium, Firefox, and WebKit.
- Auto-waiting before actions and assertions.
- Locators based on role, text, labels, test ids, CSS, and XPath.
- Network interception and mocking.
- Tracing, screenshots, videos, and HTML reports.
- Parallel execution and sharding.
- API testing through request contexts.

## Locator Strategy

Senior SDETs should prefer user-facing locators when possible. Role-based locators align with accessibility and user behavior.

Good priority order:

- `getByRole`
- `getByLabel`
- `getByText`
- `getByTestId`
- CSS selectors when semantic selectors are not available

XPath is usually a fallback, not a first choice, because it can be brittle and hard to maintain.

## Auto-Waiting

Playwright automatically waits for elements to be actionable before many operations. This reduces explicit wait code compared with Selenium. Assertions such as `expect(locator).toBeVisible()` also retry within a timeout.

Auto-waiting does not remove the need to understand application readiness. Long background jobs, eventual consistency, and asynchronous backend processing may still require domain-specific waits.

## Browser Contexts

Browser contexts isolate sessions, cookies, local storage, permissions, and geolocation. They are lighter than launching a new browser for every test.

Useful patterns:

- Create a new context per test for isolation.
- Reuse authenticated storage state for faster login setup.
- Use separate contexts to test multiple users in one scenario.

## Playwright Versus Selenium

Playwright is often faster to set up and less flaky for modern web apps because of auto-waiting and built-in tooling. Selenium has broader ecosystem history, language support, and compatibility with many enterprise grids.

Senior answer: choose based on application needs, team skills, infrastructure, browser requirements, and existing investment rather than trend alone.

## Interview Summary

A senior Playwright framework uses robust locators, isolated contexts, trace collection, parallel execution, storage state for authentication, API setup where possible, and CI sharding for speed.
