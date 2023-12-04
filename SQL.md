* Finding all emails with number of times they are repeated

```sql
SELECT email, COUNT(*) AS email_count
FROM informations
GROUP BY email
HAVING COUNT(*) > 1;
```