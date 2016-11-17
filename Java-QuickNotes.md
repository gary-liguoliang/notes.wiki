##Logging
```logger.debug("Logging in user {} with id {}", user.getName(), user.getId()); ```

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
