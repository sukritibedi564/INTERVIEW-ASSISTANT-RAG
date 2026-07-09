# Jenkins

Jenkins is a widely used automation server for building, testing, and deploying software. Senior SDETs should understand how automated tests run in Jenkins pipelines.

## Jenkins Concepts

Important concepts:

- Job: a configured automation task.
- Pipeline: code-defined workflow, usually stored in a `Jenkinsfile`.
- Agent: machine or container where steps run.
- Stage: logical section such as build, test, or deploy.
- Step: individual command or Jenkins operation.
- Parameters: runtime inputs such as browser, environment, or test suite.

## Declarative Pipeline

Declarative pipeline syntax is structured and readable. It commonly includes `agent`, `parameters`, `environment`, `stages`, and `post` sections.

SDET pipelines often include stages for dependency installation, test execution, report publishing, and artifact archiving.

## Test Execution

Jenkins can run Maven, Gradle, npm, pytest, Playwright, Selenium, REST Assured, and Appium tests. It can publish JUnit XML reports and archive screenshots, traces, videos, and logs.

For parallel test execution, Jenkins can split by browser, tag, module, or test shard.

## Credentials

Secrets should be stored in Jenkins credentials, not hardcoded in code or pipeline files. Mask secrets in logs and avoid printing tokens, passwords, or connection strings.

## Senior Interview Summary

A senior SDET should be able to explain a Jenkins test pipeline with parameters, parallel stages, report publishing, artifact archiving, credentials management, and failure notifications.
