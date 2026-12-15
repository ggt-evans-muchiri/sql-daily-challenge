# Investments in 2016

- Link: https://leetcode.com/problems/investments-in-2016/
- Difficulty: Medium

## Intuition
Use window functions to count, for each policyholder, how many rows share their `tiv_2015` value and how many share their `(lat, lon)` location. Keep rows where `tiv_2015` is shared (`> 1`) and the location is unique (`= 1`), then sum `tiv_2016` and round to two decimals. This makes one pass over the table, unlike the `IN`-subquery approach from 09-12-2026.

## Solution
```sql
WITH counts AS (
    SELECT
        tiv_2016,
        COUNT(*) OVER (PARTITION BY tiv_2015) AS same_tiv_2015,
        COUNT(*) OVER (PARTITION BY lat, lon) AS same_location
    FROM Insurance
)
SELECT ROUND(SUM(tiv_2016), 2) AS tiv_2016
FROM counts
WHERE same_tiv_2015 > 1
  AND same_location = 1;
```
