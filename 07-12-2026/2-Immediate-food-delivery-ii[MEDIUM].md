# Immediate Food Delivery II

- Link: https://leetcode.com/problems/immediate-food-delivery-ii/description/?envType=study-plan-v2&envId=top-sql-50
- Difficulty: Medium

## Intuition
Find each customer's first order using the earliest order date per customer. Keep only those first orders, then average a 1/0 flag for whether the order date matches the preferred delivery date and convert it to a percentage.

## Solution
```sql
SELECT
    ROUND(AVG(IF(order_date = customer_pref_delivery_date, 1, 0)) * 100, 2) AS immediate_percentage
FROM Delivery
WHERE (customer_id, order_date) IN (
    SELECT
        customer_id,
        MIN(order_date)
    FROM Delivery
    GROUP BY customer_id
);
```
