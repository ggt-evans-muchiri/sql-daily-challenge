# Friend Requests II: Who Has the Most Friends

- Link: https://leetcode.com/problems/friend-requests-ii-who-has-the-most-friends/
- Difficulty: Medium

## Intuition
Each accepted request is one friendship, and both the requester and the accepter gain a friend. Use `UNION ALL` to list every id from both columns, so each row adds one entry for each person. Count the entries per id and take the highest. `UNION ALL` is needed because `UNION` would remove duplicates and undercount. Counting both columns also covers people who only ever accepted requests.

## Solution
```sql
WITH all_ids AS (
    SELECT requester_id AS id FROM RequestAccepted
    UNION ALL
    SELECT accepter_id AS id FROM RequestAccepted
)
SELECT id, COUNT(*) AS num
FROM all_ids
GROUP BY id
ORDER BY num DESC
LIMIT 1;
```
