# REST Assured

REST Assured is a Java library for testing REST APIs. It provides a readable given-when-then style for request setup, execution, and validation.

## Core Pattern

REST Assured tests often follow this structure:

- `given`: request configuration such as base URI, headers, authentication, path parameters, query parameters, and body.
- `when`: HTTP method and endpoint.
- `then`: assertions for status code, headers, response body, schema, and timing.

## What to Validate

Strong API tests validate more than HTTP status codes.

Validate:

- Status code.
- Response body fields.
- JSON schema or contract.
- Headers and content type.
- Error responses.
- Authentication and authorization.
- Database or downstream side effects when appropriate.

## Framework Design

A maintainable REST Assured framework includes:

- Base request specification.
- Reusable authentication helpers.
- API client classes by domain.
- POJOs or records for request and response bodies.
- Schema validation for contracts.
- Test data builders.
- Logging filters that avoid leaking secrets.

## Positive and Negative Testing

Senior SDETs should include both positive and negative tests.

Examples:

- Valid request creates a resource.
- Missing mandatory field returns 400.
- Unauthorized request returns 401.
- Forbidden role returns 403.
- Duplicate resource returns expected conflict behavior.
- Invalid path parameter returns 404.

## Contract Testing

REST Assured can validate JSON schemas, but contract testing may also use tools such as Pact or OpenAPI validation. Contract tests protect integration boundaries and catch breaking changes before full end-to-end tests.

## Interview Summary

REST Assured is best used with reusable specs, domain API clients, schema validation, test data builders, and clear negative coverage. Senior candidates should explain API test strategy, not only syntax.
