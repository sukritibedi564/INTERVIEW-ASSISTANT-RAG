# Test Strategy for Senior SDETs

Senior SDETs are expected to design a practical test strategy, not only write automation scripts. A good strategy balances risk, speed, cost, reliability, and business value.

## Test Pyramid

The test pyramid encourages many unit tests, a moderate number of API or integration tests, and fewer UI end-to-end tests.

UI tests are valuable for critical user journeys but should not carry all validation. API, component, and contract tests usually give faster and more stable coverage.

## Risk-Based Testing

Risk-based testing prioritizes areas with high business impact, frequent change, complex logic, regulatory exposure, customer visibility, or historical defects.

Senior SDETs should ask:

- What can fail?
- How likely is it?
- What is the impact?
- How quickly do we need feedback?
- Which layer can test this most effectively?

## Automation Selection

Automate stable, repeatable, high-value checks. Avoid automating scenarios that are unclear, highly volatile, one-time only, or better suited for exploratory testing.

Good automation candidates:

- Smoke tests.
- Regression tests.
- API contract checks.
- Data validation.
- Critical user journeys.
- High-risk calculations.

## Test Data

Reliable automation needs controlled test data. Options include seeded data, API-created data, database setup, synthetic data, or isolated test tenants.

Senior candidates should discuss cleanup, idempotency, uniqueness, and privacy.

## Interview Summary

A senior test strategy explains what to test, where to test it, when to run it, what data is needed, how failures are diagnosed, and how quality signals influence release decisions.
