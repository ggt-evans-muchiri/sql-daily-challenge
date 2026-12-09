# Consecutive Numbers

- Link: https://leetcode.com/problems/consecutive-numbers
- Difficulty: Medium

## Intuition
Self-join the Logs table three times so each row lines up with the next two rows by id. Keep the rows where all three numbers are the same, and use `DISTINCT` so each number appears only once.

## Solution
```sql
SELECT DISTINCT l1.num AS ConsecutiveNums
FROM Logs AS l1
INNER JOIN Logs AS l2
    ON l1.num = l2.num
    AND l1.id = l2.id - 1
INNER JOIN Logs AS l3
    ON l2.num = l3.num
    AND l2.id = l3.id - 1;
```
