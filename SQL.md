## Basic SQL

### Drop Table, Create Table
```Java
    String dropTable = "DROP TABLE IF EXISTS EMPLOYEE";
    String createTable = "CREATE TABLE EMPLOYEE (\n" +
            "SID           INTEGER,\n" +
            "REPORT_TO     INTEGER,\n" +
            "NAME_FIRST    NVARCHAR(32),\n" +
            "NAME_LAST     NVARCHAR(32),\n" +
            "EMAIL         VARCHAR(128),\n" +
            "ADDRESS       NVARCHAR(256),\n" +
            "DATE_OF_BIRTH DATE\n" +
            ");\n";
    String createIndexId = "CREATE INDEX IDX_SID ON EMPLOYEE(SID)";
    String createIndexReportTo = "CREATE INDEX IDX_REPORT_TO_SID ON EMPLOYEE(REPORT_TO)";
    String selectCount = "SELECT COUNT(1) FROM EMPLOYEE";
```
### Insert Record
```
statement.execute(String.format("INSERT INTO EMPLOYEE (SID, REPORT_TO, NAME_FIRST, NAME_LAST, EMAIL, ADDRESS, DATE_OF_BIRTH)" +
     " VALUES (%d, %d, 'EMP-FIRST-NAME', 'EMP-LAST-NAME', 'email@company.com', '#1 Hacker Road', '1980-11-25');", id, id - 1));
            
```

## JDBC Connection String
 - **H2 (FileBased)**: ```jdbc:h2:/tmp/h2-test/db```
 - **H2 (InMemory)**: ```jdbc:h2:mem:test```
 - **MySQL**: ```jdbc:mysql://localhost:3307/testDB```


## SQL Command Line
```SQL
mysql -u root

show databases;

SHOW VARIABLES WHERE Variable_name = 'port';
SELECT User FROM mysql.user;
select user();

CREATE DATABASE pt;

```

## SQL Server
**drop table if exists**
```sql
IF OBJECT_ID('dbo.Product, 'U') IS NOT NULL
 DROP TABLE dbo.Product;
```
[since MSSQL 2016](https://blogs.msdn.microsoft.com/sqlserverstorageengine/2015/11/03/drop-if-exists-new-thing-in-sql-server-2016/): ```DROP TABLE IF EXISTS dbo.Product```

## MySQL

```sql
mysql> show databases;
mysql> SELECT User FROM mysql.user; -- show users
mysql> select * from mysql.db where db = 'db1'; -- show user accesses
mysql>  GRANT ALL ON db1.* TO user1
```
