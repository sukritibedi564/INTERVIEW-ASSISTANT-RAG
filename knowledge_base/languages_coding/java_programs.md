# Java Coding Programs

Senior SDET interviews commonly include practical coding tasks. The goal is not only to produce a correct solution but to explain complexity, edge cases, and test coverage.

## String Programs

Common problems:

- Reverse a string without using built-in reverse helpers.
- Check whether a string is a palindrome.
- Count character frequency.
- Find the first non-repeated character.
- Remove duplicate characters while preserving order.
- Check whether two strings are anagrams.

For character frequency, use `Map<Character, Integer>`. For preserving insertion order, use `LinkedHashMap`.

## Array and List Programs

Common problems:

- Find the second largest number.
- Move zeros to the end.
- Find duplicates.
- Merge two sorted arrays.
- Find missing number from 1 to n.
- Remove duplicates from a list.

Senior candidates should mention null input, empty input, duplicate values, negative numbers, and performance.

## Number Programs

Common problems:

- Prime number check.
- Fibonacci sequence.
- Factorial.
- Armstrong number.
- Reverse an integer.
- Sum of digits.

Recursive answers should explain stack depth and iterative alternatives.

## Automation-Oriented Coding

Interviewers may ask coding tasks based on testing:

- Parse JSON and validate fields.
- Compare expected and actual lists regardless of order.
- Read test data from CSV or Excel.
- Retry an operation with timeout.
- Build a small utility to normalize strings from UI and API responses.

## Complexity Expectations

Senior SDETs should discuss time and space complexity. For example, an anagram check using character frequency is usually O(n) time and O(k) space where k is the number of distinct characters.

## Interview Summary

Practice writing clean Java programs aloud. Explain assumptions, edge cases, complexity, and how the function would be tested.
