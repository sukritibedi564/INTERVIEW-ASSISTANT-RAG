# Performance, Security, and Accessibility Testing

Senior SDETs often contribute to non-functional testing strategy. They are not always dedicated specialists, but they should know when and how to include performance, security, and accessibility checks.

## Performance Testing

Performance testing evaluates response time, throughput, resource usage, scalability, and stability.

Common test types:

- Load testing validates expected traffic.
- Stress testing pushes beyond expected limits.
- Spike testing checks sudden traffic increases.
- Soak testing checks behavior over long duration.

Tools include JMeter, k6, Gatling, Locust, and cloud-based services.

## Security Testing

Security testing checks authentication, authorization, input validation, data exposure, secrets handling, and common vulnerabilities.

SDETs should know basics from OWASP, including injection, broken access control, security misconfiguration, sensitive data exposure, and vulnerable dependencies.

Automation can include dependency scanning, static analysis, API authorization tests, and basic dynamic checks.

## Accessibility Testing

Accessibility testing ensures software can be used by people with disabilities. Important areas include keyboard navigation, screen-reader labels, color contrast, focus order, semantic roles, and error messaging.

Tools such as axe can catch many issues, but manual checks are still needed for real usability.

## Interview Summary

A senior SDET should explain where non-functional tests fit in the pipeline, what tools can help, and how to turn findings into actionable quality gates.
