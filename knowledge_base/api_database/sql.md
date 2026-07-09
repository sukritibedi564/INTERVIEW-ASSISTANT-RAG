# SQL for SDET Interviews

Senior SDETs need SQL for test data setup, validation, troubleshooting, and reporting. Interview questions often cover joins, aggregations, filtering, constraints, and performance basics.

## Core SQL

Important clauses:

- `SELECT` chooses columns.
- `FROM` chooses tables.
- `WHERE` filters rows before grouping.
- `GROUP BY` groups rows.
- `HAVING` filters after grouping.
- `ORDER BY` sorts results.

Execution order is logically closer to `FROM`, `WHERE`, `GROUP BY`, `HAVING`, `SELECT`, `ORDER BY`.

## Joins

Common joins:

- Inner join returns matching rows from both tables.
- Left join returns all rows from the left table and matching rows from the right table.
- Right join returns all rows from the right table and matching rows from the left table.
- Full outer join returns matched and unmatched rows from both tables when supported.
- Cross join returns combinations of rows.

Interviewers often ask for customers with no orders. This is commonly solved with a left join and `WHERE orders.id IS NULL`.

## Aggregations

Know `COUNT`, `SUM`, `AVG`, `MIN`, and `MAX`.

Use `GROUP BY` for grouped metrics and `HAVING` for filtering groups, such as customers with more than three orders.

## Window Functions

Senior candidates may be asked about `ROW_NUMBER`, `RANK`, `DENSE_RANK`, and partitioned aggregates. These are useful for duplicate detection, top-n-per-group queries, and latest-record selection.

## Testing Use Cases

SDETs use SQL to:

- Validate API or UI changes persisted correctly.
- Prepare test data.
- Clean test data.
- Compare source and target systems.
- Investigate production-like defects.

## Senior Interview Summary

A senior SDET should write joins and aggregations confidently, understand constraints and indexes at a practical level, and know how to use SQL safely for test validation without making tests overly dependent on implementation details.
