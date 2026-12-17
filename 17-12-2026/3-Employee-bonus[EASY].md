# Employee Bonus

- Link: https://leetcode.com/problems/employee-bonus/
- Difficulty: Easy

## Intuition
`LEFT JOIN` keeps every employee, including those with no row in `Bonus`, whose `bonus` comes back as `NULL`. Keep employees whose bonus is under 1000 or missing. The `IS NULL` check is needed because `NULL < 1000` is not true.

## Solution
```sql
SELECT e.name, b.bonus
FROM Employee e
LEFT JOIN Bonus b
    ON e.empId = b.empId
WHERE b.bonus < 1000
   OR b.bonus IS NULL;
```
