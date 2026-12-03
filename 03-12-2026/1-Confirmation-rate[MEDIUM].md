# Confirmation Rate

- Link: https://leetcode.com/problems/confirmation-rate/?envType=study-plan-v2&envId=top-sql-50
- Difficulty: Medium

## Intuition
Left join confirmations to every signup so users without confirmation records remain included, then average the 1/0 confirmation flag for each user.

## Solution
```sql
SELECT
    s.user_id,
    ROUND(AVG(IF(c.action = 'confirmed', 1, 0)), 2) AS confirmation_rate
FROM Signups AS s
LEFT JOIN Confirmations AS c
    ON s.user_id = c.user_id
GROUP BY s.user_id;
```
