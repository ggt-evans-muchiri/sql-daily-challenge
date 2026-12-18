# Not Boring Movies

- Link: https://leetcode.com/problems/not-boring-movies/
- Difficulty: Easy

## Intuition
Keep movies with an odd id (`id % 2 = 1`) whose description is not `'boring'`, then sort by rating from highest to lowest.

## Solution
```sql
SELECT id, movie, description, rating
FROM Cinema
WHERE id % 2 = 1
  AND description <> 'boring'
ORDER BY rating DESC;
```
