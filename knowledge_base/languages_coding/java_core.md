# Java for Senior SDET Interviews

Senior SDETs using Java should be comfortable with object-oriented programming, collections, exceptions, streams, concurrency basics, testing libraries, and clean framework code.

## OOP Concepts

Core object-oriented concepts:

- Encapsulation hides implementation details behind public methods.
- Inheritance allows a class to reuse behavior from a parent class.
- Polymorphism allows the same interface or method call to behave differently based on implementation.
- Abstraction exposes essential behavior while hiding complexity.

Interview answers should include examples from test frameworks, such as a `BasePage`, browser-specific driver factory implementations, or common interfaces for API clients.

## Collections

Important Java collections:

- `List` preserves order and allows duplicates.
- `Set` prevents duplicates.
- `Map` stores key-value pairs.
- `Queue` supports ordered processing.

Know when to use `ArrayList`, `LinkedList`, `HashSet`, `LinkedHashSet`, `TreeSet`, `HashMap`, `LinkedHashMap`, and `ConcurrentHashMap`.

## Exceptions

Checked exceptions must be handled or declared. Unchecked exceptions extend `RuntimeException`.

Automation frameworks should not catch every exception blindly. Good error handling adds useful context, captures artifacts, and allows the test framework to report failures clearly.

## Streams and Lambdas

Streams are useful for filtering, mapping, grouping, and collecting test data or UI text.

Example uses:

- Convert a list of web element texts into normalized strings.
- Filter API response objects by status.
- Group test data by category.

Do not use streams when a simple loop is clearer for the team.

## Concurrency Basics

Parallel test execution requires understanding thread safety. Static mutable state, shared drivers, shared test data, and non-thread-safe date formatters can cause flaky behavior.

Use `ThreadLocal` for per-thread WebDriver, immutable objects for shared configuration, and thread-safe collections only when shared mutation is truly needed.

## Senior Interview Summary

A senior SDET should write Java that is readable, maintainable, testable, and safe under parallel execution. The strongest answers connect Java concepts directly to automation framework design.
