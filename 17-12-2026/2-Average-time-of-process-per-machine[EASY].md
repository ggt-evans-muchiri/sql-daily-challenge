# Average Time of Process per Machine

- Link: https://leetcode.com/problems/average-time-of-process-per-machine/
- Difficulty: Easy

## Intuition
For each machine, the average processing time equals the average `end` timestamp minus the average `start` timestamp. Use conditional aggregation: `CASE` keeps only the matching timestamps and `AVG` ignores the `NULL`s, so one `GROUP BY` replaces two correlated subqueries.

## Solution
```sql
SELECT
    machine_id,
    ROUND(
        AVG(CASE WHEN activity_type = 'end' THEN timestamp END)
        - AVG(CASE WHEN activity_type = 'start' THEN timestamp END),
        3
    ) AS processing_time
FROM Activity
GROUP BY machine_id;
```
