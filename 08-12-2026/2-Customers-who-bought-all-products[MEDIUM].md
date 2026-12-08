# Customers Who Bought All Products

- Link: https://leetcode.com/problems/customers-who-bought-all-products/
- Difficulty: Medium

## Intuition
Count the distinct products each customer bought and keep customers whose count equals the total number of products in the Product table.

## Solution
```sql
SELECT customer_id
FROM Customer
GROUP BY customer_id
HAVING COUNT(DISTINCT product_key) =
(
    SELECT COUNT(*)
    FROM Product
);
```
