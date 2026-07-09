# Git, Docker, and Kubernetes for SDETs

Senior SDETs frequently work with source control, containers, and container orchestration. They should understand these tools enough to build, run, debug, and scale automated tests.

## Git

Important Git topics:

- Branching and merging.
- Pull requests.
- Rebasing versus merging.
- Resolving conflicts.
- Tags and releases.
- Reading commit history.
- Using `.gitignore`.

SDETs should keep automation code reviewed, versioned, and aligned with application changes.

## Docker

Docker packages applications and test dependencies into containers. Test automation can use Docker for consistent execution environments.

Common SDET uses:

- Run tests in a known image.
- Start browsers in containers.
- Run dependent services for integration tests.
- Package test tooling for CI.

Docker Compose is useful for local integration environments with multiple services.

## Kubernetes

Kubernetes orchestrates containers. SDETs may need to understand pods, deployments, services, config maps, secrets, namespaces, and logs.

Testing concerns:

- Validate deployments after release.
- Read pod logs for failures.
- Confirm service endpoints and health checks.
- Understand environment configuration.
- Run test jobs inside a cluster when appropriate.

## Interview Summary

A senior SDET should use Git confidently, containerize test execution with Docker when useful, and understand Kubernetes basics well enough to debug test environment and deployment issues.
