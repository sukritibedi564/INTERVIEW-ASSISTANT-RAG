# CI/CD for SDETs

Senior SDETs are expected to design automated tests that fit CI/CD pipelines. The goal is fast feedback, reliable gating, useful reporting, and scalable execution.

## Pipeline Stages

Common pipeline stages:

- Checkout source code.
- Install dependencies.
- Static analysis and linting.
- Unit tests.
- Build artifact.
- API or component tests.
- UI smoke tests.
- Deploy to test environment.
- Regression, performance, or security tests as needed.
- Publish reports and artifacts.

Not every test belongs in every pull request. Slow and broad tests can run nightly, on release branches, or after deployment.

## Test Pyramid and Pipeline Design

Fast tests should run earlier. UI tests should be fewer and focused on critical user journeys. API and component tests usually provide broader coverage with better speed and stability.

Senior SDETs should classify tests as:

- PR checks for fast confidence.
- Merge or mainline checks for integration confidence.
- Nightly regression for broader coverage.
- Release validation for final production readiness.

## Artifacts

Useful test artifacts:

- Test report.
- Screenshots on failure.
- Videos or traces for UI tests.
- API request and response logs with secrets masked.
- Browser console logs.
- Environment and build metadata.

## Flaky Test Management

CI/CD requires active flaky-test management. Quarantine can protect the pipeline temporarily, but the team should track ownership, frequency, and root cause.

Retries should be limited and visible. Silent retries can hide real quality problems.

## Interview Summary

A strong SDET designs pipelines that run the right tests at the right time, publish actionable artifacts, support parallel execution, and keep quality gates reliable.
