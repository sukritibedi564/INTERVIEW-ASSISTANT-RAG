# BDD Cucumber

Cucumber is a BDD tool that maps plain-language Gherkin scenarios to executable step definitions. In Java automation frameworks, Cucumber is often paired with Selenium, REST Assured, JUnit, or TestNG.

## Gherkin Basics

Gherkin uses `Feature`, `Scenario`, `Given`, `When`, `Then`, `And`, and `But`.

- `Given` describes preconditions.
- `When` describes the action.
- `Then` describes the expected outcome.

Scenarios should describe business behavior, not implementation details. Avoid steps such as "click the blue submit button" unless the UI detail is truly the behavior being tested.

## Good Scenario Style

Good BDD scenarios are readable by product, QA, and engineering stakeholders. They should be concise and focused on one behavior.

Strong example:

`Given an active customer has an unpaid invoice`
`When the customer pays the invoice by card`
`Then the invoice status should become paid`

Weak example:

`Given I launch Chrome and maximize the browser`
`When I click xpath //div[2]/button[1]`
`Then I wait 5 seconds`

## Step Definitions

Step definitions should delegate work to page objects, API clients, and domain helpers. They should not become large procedural scripts.

Good step definition responsibilities:

- Parse scenario parameters.
- Call page, service, or domain methods.
- Store scenario context when needed.
- Assert outcomes using clear assertion libraries.

## Hooks and Tags

Cucumber hooks such as `@Before` and `@After` handle setup and cleanup. Tags such as `@smoke`, `@regression`, `@api`, `@ui`, and `@wip` help organize execution.

Senior SDETs should warn against overusing hooks for hidden test logic. Hooks should manage infrastructure, not hide business steps.

## Data Tables and Scenario Outlines

Use Scenario Outline for examples that share the same flow with different input values. Use Data Tables when a scenario needs structured data.

Do not create massive example tables that make failures hard to diagnose. Large data coverage is often better handled in lower-level unit or API tests.

## Interview Summary

Cucumber is useful when teams need shared behavior documentation and executable acceptance tests. It is not automatically better than code-based tests. It adds value when Gherkin is written collaboratively and kept at the business behavior level.
