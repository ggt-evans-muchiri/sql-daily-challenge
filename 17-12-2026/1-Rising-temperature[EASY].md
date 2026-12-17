# Rising Temperature

- Link: https://leetcode.com/problems/rising-temperature/
- Difficulty: Easy

## Intuition
Self-join `Weather` so each day is paired with the day before it, using `DATEDIFF(...) = 1`. Keep the days where the temperature is higher than the previous day's. `DATEDIFF` compares actual dates, so it works even if ids are not in date order.

## Solution
```sql
SELECT today.id
FROM Weather today
JOIN Weather yesterday
    ON DATEDIFF(today.recordDate, yesterday.recordDate) = 1
WHERE today.temperature > yesterday.temperature;
```
