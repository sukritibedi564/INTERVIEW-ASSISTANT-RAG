# SDET System Design

Senior SDET interviews often include system design for automation platforms, test frameworks, or quality gates. The interviewer wants to see architecture thinking, tradeoffs, and operational awareness.

## Automation Platform Design

A test automation platform may include:

- Test code repositories.
- Shared framework libraries.
- Test data service.
- Environment configuration.
- Execution orchestrator.
- Reporting dashboard.
- Flaky test tracking.
- CI/CD integration.
- Notification and ownership workflows.

## Designing a UI Automation Framework

Discuss:

- Test runner and language.
- Browser and device coverage.
- Page or component model.
- Driver and session management.
- Parallel execution.
- Reporting and artifacts.
- Configuration by environment.
- CI integration.

## Designing API Test Automation

Discuss:

- API client layer.
- Request and response models.
- Authentication.
- Schema or contract validation.
- Test data builders.
- Negative tests.
- Idempotent cleanup.
- Service virtualization or mocks when dependencies are unstable.

## Designing for Scale

Scale concerns include test duration, parallelism, test data conflicts, environment capacity, flaky tests, and report usability.

A senior SDET should propose sharding, tagging, historical timing, isolated data, containerized runners, and actionable dashboards.

## Interview Summary

Strong SDET system design answers start with requirements and constraints, propose a layered architecture, explain tradeoffs, and include observability, maintenance, and failure triage.
