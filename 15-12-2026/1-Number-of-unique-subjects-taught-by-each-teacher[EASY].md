# Number of Unique Subjects Taught by Each Teacher

- Link: https://leetcode.com/problems/number-of-unique-subjects-taught-by-each-teacher/
- Difficulty: Easy

## Intuition
A teacher can teach the same subject in several departments, so each subject can appear more than once per teacher. Group by teacher and use `COUNT(DISTINCT subject_id)` so each subject is counted only once.

## Solution
```sql
SELECT teacher_id, COUNT(DISTINCT subject_id) cnt
FROM Teacher
GROUP BY teacher_id;
```
