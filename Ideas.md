### raw

To allow insertions of dynamic raw parts of an SQL query we can add support of a syntax like `$raw:someName(optionA|optionB)`. Example:

```sql
SELECT * FROM users ORDER BY $raw:orderBy(name|age)
```

The `orderBy` becomes one of the parameters with a type `[#name | #age]`. Under the hood we send both versions to the DB server, and make sure both versions of the query have the same input/output types.