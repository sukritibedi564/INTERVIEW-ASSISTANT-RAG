
# Page Object Model

Page Object Model, or POM, is a design pattern that encapsulates UI locators and page behavior in page classes. Tests call page methods instead of directly manipulating locators throughout the test code.

## Purpose

POM improves maintainability by keeping locator changes localized. It also makes tests easier to read because test classes can express user intent rather than Selenium mechanics.

Example test intent:

- Open login page.
- Log in as an admin user.
- Create a customer.
- Verify the customer appears in search results.

The test should not expose every CSS selector or wait condition.

## Good Page Object Design

Good page objects contain:

- Locators for elements owned by that page or component.
- Actions users can perform on the page.
- Page-level assertions or state-check methods where appropriate.
- Waits required before interacting with unstable elements.

Avoid page objects that expose raw `WebElement` fields to tests. Exposing internals makes tests tightly coupled to the UI.

## Return Types

Page methods can return the same page, a different page, or a component depending on navigation.

Examples:

- `loginAs(user)` returns `DashboardPage`.
- `searchFor(text)` returns `SearchResultsPage`.
- `openFilterPanel()` returns `FilterPanel`.

This makes workflows expressive and helps model navigation.

## Component Objects

Modern applications often reuse headers, tables, modals, calendars, menus, and grids. Component objects avoid repeating locator and action logic across many page classes.

Use component objects when the same UI behavior appears in multiple places. Do not create a component for every single element; abstraction should reduce real duplication.

## Common Mistakes

Senior SDETs should be able to identify these mistakes:

- Huge page classes containing unrelated workflows.
- Assertions scattered randomly across page and test layers without a clear convention.
- Methods named after clicks rather than user outcomes.
- Static WebDriver or static elements that break parallel tests.
- Heavy use of sleeps instead of explicit waits.

## Interview Summary

POM is valuable because it separates test intent from UI implementation details. A mature framework often combines POM with component objects, fluent navigation, explicit waits, and service/API helpers for test setup.
