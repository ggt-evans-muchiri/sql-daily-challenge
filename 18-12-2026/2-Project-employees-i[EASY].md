# Project Employees I

- Link: https://leetcode.com/problems/project-employees-i/
- Difficulty: Easy

## Intuition
Join each project to its employees to get their years of experience, then group by project and average them, rounded to two decimals. `GROUP BY` already returns one row per project, so there is no need for a window function with `DISTINCT`.

## Solution
```sql
SELECT
    p.project_id,
    ROUND(AVG(e.experience_years), 2) AS average_years
FROM Project p
JOIN Employee e
    ON p.employee_id = e.employee_id
GROUP BY p.project_id;
```
