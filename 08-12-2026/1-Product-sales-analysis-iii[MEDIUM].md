# Product Sales Analysis III

- Link: https://leetcode.com/problems/product-sales-analysis-iii/
- Difficulty: Medium

## Intuition
Rank each product's sales by year so the earliest year gets rank 1. Using `RANK()` keeps every sale from that first year when there are several, then filter to rank 1.

## Solution
```sql
WITH CTE AS (
    SELECT *, 
        RANK() OVER(PARTITION BY product_id ORDER BY year) ranked
    FROM Sales
)

SELECT product_id, year first_year, quantity, price
FROM CTE
WHERE ranked = 1;
```
