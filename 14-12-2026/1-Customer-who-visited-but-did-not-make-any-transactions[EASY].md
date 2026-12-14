# Customer Who Visited but Did Not Make Any Transactions

- Link: https://leetcode.com/problems/customer-who-visited-but-did-not-make-any-transactions/
- Difficulty: Easy

## Intuition
`LEFT JOIN` every visit to its transactions. A visit with no matching transaction gets a `NULL` `transaction_id`, so filtering on `IS NULL` keeps only visits without a purchase. Then group by customer and count those visits.

## Solution
```sql
SELECT v.customer_id, COUNT(*) count_no_trans
FROM Visits v
LEFT JOIN Transactions t
ON v.visit_id = t.visit_id
WHERE t.transaction_id IS NULL
GROUP BY v.customer_id;
```
