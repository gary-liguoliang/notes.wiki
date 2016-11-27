##Logging
```logger.debug("Logging in user {} with id {}", user.getName(), user.getId()); ```

## JDBC
```Java
Connection connection = DriverManager.getConnection("jdbc:h2:mem:testDb", "sa", "");
Statement statement = connection.createStatement();
statement.execute(dropTable);
statement.execute(createTable);
connection.setAutoCommit(false);

PreparedStatement ps = connection.prepareStatement("INSERT INTO EMPLOYEE (SID, REPORT_TO, NAME)" +
                " VALUES (?, ?, 'EMP-NAME');");
int id = 1;
while (id <= 10) {
    ps.setInt(1, id);
    ps.setInt(2, id - 1);
    ps.execute();
    id++;
  }
connection.commit();
```

##Timeout
```java
public static void main(String[] args) throws Exception {
        ExecutorService executor = Executors.newSingleThreadExecutor();
        Future<String> future = executor.submit(new Task());

        try {
            System.out.println("Started..");
            System.out.println(future.get(3, TimeUnit.SECONDS));
            System.out.println("Finished!");
        } catch (TimeoutException e) {
            future.cancel(true);
            System.out.println("Terminated!");
        }

        executor.shutdownNow();
    }
```
[example](http://stackoverflow.com/questions/2275443/how-to-timeout-a-thread)

##Time
### check duration 
```java
long startTime = System.nanoTime();
//...
long endTime = System.nanoTime();
long duration = TimeUnit.NANOSECONDS.toMinutes(endTime - startTime);
```

## java CMD
```
java Djava.library.path=D:\dev\libs\JDBC\ -jar hello.jar
```
