
## T-SQL SQL Server
**get SQL Server version**
```sql
SELECT @@VERSION
```

**IF...ELSE**
```sql 
IF @VAR = 'UAT'
BEGIN
    PRINT '@UAT'
END
```

**SQLCMD**
- run sql
```sqlcmd -S hostname\db -v VAR1='V1' -U user -P password -i input.sql -o output.log```
- [get variable in SQL](https://msdn.microsoft.com/en-us/library/ms188714.aspx)
```PRINT $(VAR1)```
