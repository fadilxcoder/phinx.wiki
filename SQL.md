* Finding all emails with number of times they are repeated

```sql
SELECT email, COUNT(*) AS email_count
FROM informations
GROUP BY email
HAVING COUNT(*) > 1;
```

* Get DB size

```sql
SELECT table_schema "DB Name", ROUND(SUM(data_length + index_length) / 1024 / 1024, 1) "DB Size in MB"
FROM information_schema.tables
GROUP BY table_schema;