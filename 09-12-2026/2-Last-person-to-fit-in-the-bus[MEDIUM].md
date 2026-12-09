# Last Person to Fit in the Bus

- Link: https://leetcode.com/problems/last-person-to-fit-in-the-bus
- Difficulty: Medium

## Intuition
Calculate a running total of weight in boarding order. Keep the people whose running total is within the 1000 kg limit, then take the one with the highest total, who is the last person to board.

## Solution
```sql
SELECT person_name
FROM (
    SELECT
        *,
        SUM(weight) OVER (ORDER BY turn) AS total_weight
    FROM Queue
) AS q
WHERE total_weight <= 1000
ORDER BY total_weight DESC
LIMIT 1;
```
