# Python for SDET Interviews

Python is widely used for API testing, data validation, scripting, test tooling, and automation frameworks. Senior SDETs should know both language fundamentals and testing ecosystem patterns.

## Core Python Topics

Important topics:

- Lists, tuples, sets, and dictionaries.
- List comprehensions and generator expressions.
- Functions, default arguments, `*args`, and `**kwargs`.
- Classes, inheritance, and composition.
- Exceptions and context managers.
- Modules, packages, and virtual environments.

## Pytest

Pytest is a common Python test framework. Key features include:

- Simple `assert` statements.
- Fixtures for setup and dependency injection.
- Parametrization for data-driven tests.
- Markers for grouping tests.
- Plugins for reports, parallel execution, and coverage.

Senior candidates should understand fixture scopes: function, class, module, package, and session.

## API Testing in Python

The `requests` library is commonly used for API testing. Good API tests validate status codes, headers, response schema, response body, error messages, and side effects.

Use JSON schema validation or typed models when response structure matters. Avoid brittle assertions that depend on field order unless order is part of the contract.

## Python Automation Use Cases

Python is useful for:

- Data setup and cleanup scripts.
- Log parsing.
- Test result aggregation.
- API contract tests.
- Cloud or CI automation.
- Lightweight command-line tools for QA workflows.

## Senior Interview Summary

A senior SDET should be able to build maintainable pytest suites with fixtures, parametrization, API clients, clear assertions, and CI-friendly reports.
