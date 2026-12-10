# Second Highest Salary

- Link: https://leetcode.com/problems/second-highest-salary
- Difficulty: Medium

## Intuition
Rank the salaries from highest to lowest with `DENSE_RANK()` so tied salaries share a rank. Take the salary ranked second, using `MAX` so the query returns `NULL` when there is no second highest salary.

## Solution
```sql
WITH ranked_salaries AS (
    SELECT *,
    DENSE_RANK() OVER(ORDER BY salary DESC) ranked
    FROM Employee
)

SELECT
    MAX(CASE
        WHEN ranked = 2 THEN salary
    END) SecondHighestSalary
FROM ranked_salaries;
```
