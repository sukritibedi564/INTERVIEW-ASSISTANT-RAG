# Azure DevOps

Azure DevOps provides Boards, Repos, Pipelines, Test Plans, and Artifacts. SDETs most often interact with Azure Repos, Azure Pipelines, and test reporting.

## Azure Pipelines

Azure Pipelines can be defined in YAML. A pipeline contains triggers, variables, stages, jobs, steps, and tasks.

Common SDET pipeline tasks:

- Restore dependencies.
- Build application or test project.
- Run unit, API, UI, or performance tests.
- Publish test results.
- Publish artifacts.
- Deploy to test environments.

## Variables and Secrets

Variables can parameterize environment, browser, suite, or endpoint. Secrets should be stored securely in variable groups, Azure Key Vault, or pipeline secret variables.

Never print secrets in logs.

## Test Reporting

Azure Pipelines supports publishing JUnit, NUnit, VSTest, and other result formats. Good reports include build number, commit, environment, suite name, and failure artifacts.

## Environments and Approvals

Azure DevOps can model environments and approvals for deployments. Test automation can run after deployment and before approval gates.

## Interview Summary

A senior SDET should explain how Azure Pipelines runs test suites using YAML, variables, secure secrets, test result publishing, artifacts, and environment-based gates.
