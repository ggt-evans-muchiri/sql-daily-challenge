# Managers with at Least 5 Direct Reports

- Link: https://leetcode.com/problems/managers-with-at-least-5-direct-reports/
- Difficulty: Medium

## Intuition
Join each employee to the employees who report to them, then group by the manager and return managers with at least five direct reports.

## Solution
```sql
SELECT e.name
FROM Employee AS e
INNER JOIN Employee AS m
    ON m.managerId = e.id
GROUP BY e.id, e.name
HAVING COUNT(m.id) >= 5;
```