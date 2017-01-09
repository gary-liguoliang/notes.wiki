
## T-SQL SQL Server
**[GO](https://msdn.microsoft.com/en-us/library/ms188037.aspx)**
```sql
GO [count]  
```
Signals the end of a batch of Transact-SQL statements to the SQL Server utilities.count-is a positive integer. The batch preceding GO will execute the specified number of times.


**get SQL Server version**
```sql
SELECT @@VERSION
```

**[IF...ELSE](https://msdn.microsoft.com/en-us/library/ms182717.aspx)**
```sql 
IF @VAR = 'UAT'
BEGIN
    PRINT '@UAT'
END
```

**Check whether record exists**
```sql
IF NOT EXISTS (SELECT TOP 10 * FROM USERS WHERE USER_NAME = 'bot')
    BEGIN
        -- SQL
    END
```

**SQLCMD**
- run sql
```cmd
sqlcmd -S hostname\db -v VAR1='V1' -U user -P password -i input.sql -o output.log
sqlcmd -Q "SELECT * FROM AdventureWorks2012.Person.Person" -o MyOutput.txt  
-q "cmdline query"  -Q "cmdline query" (and exit)

```
- [get variable in SQL](https://msdn.microsoft.com/en-us/library/ms188714.aspx)
```PRINT $(VAR1)```


