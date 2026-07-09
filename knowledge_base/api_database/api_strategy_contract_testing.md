# API Strategy and Contract Testing

Senior SDETs should be able to design API test coverage across functional behavior, contracts, security, performance, and integration boundaries.

## API Test Layers

Useful API coverage includes:

- Smoke tests for core service availability.
- Functional tests for business behavior.
- Negative tests for validation and authorization.
- Contract tests for request and response compatibility.
- Integration tests for downstream behavior.
- Performance checks for latency and throughput.

## Contract Testing

Contract testing verifies that services agree on expected request and response structures. It is especially useful for microservices and independently deployed teams.

Common approaches:

- OpenAPI schema validation.
- Consumer-driven contracts with tools such as Pact.
- Backward compatibility checks in CI.

Contract tests should catch breaking field removals, type changes, required-field changes, and incompatible status-code behavior.

## Test Data

API tests should create their own data through APIs or controlled fixtures when possible. Direct database setup can be useful but may couple tests to implementation details.

Good test data practices:

- Use unique identifiers.
- Clean up created resources.
- Keep tests idempotent.
- Avoid depending on shared mutable data.
- Mask secrets in request and response logs.

## Senior Interview Summary

A senior API strategy combines REST Assured or equivalent tooling with reusable clients, schema validation, negative coverage, secure logging, data builders, contract tests, and CI-friendly execution.
