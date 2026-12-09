# Investments in 2016

- Link: https://leetcode.com/problems/investments-in-2016/
- Difficulty: Medium

## Intuition
Keep policyholders whose `tiv_2015` value is shared with at least one other policyholder, and whose `(lat, lon)` location is unique. Then sum their `tiv_2016` values and round to two decimals.

## Solution
```sql
SELECT ROUND(SUM(tiv_2016), 2) AS tiv_2016
FROM Insurance
WHERE tiv_2015 IN (
    SELECT tiv_2015
    FROM Insurance
    GROUP BY tiv_2015
    HAVING COUNT(*) > 1
)
AND (lat, lon) IN (
    SELECT lat, lon
    FROM Insurance
    GROUP BY lat, lon
    HAVING COUNT(*) = 1
);
```
