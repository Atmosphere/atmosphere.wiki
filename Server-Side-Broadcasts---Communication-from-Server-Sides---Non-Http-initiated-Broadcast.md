Once an AtmosphereResource gets suspended, you can initiate server push (or broadcast) at any moment. For example, the following code will broadcast every 10 seconds to all AtmosphereResource associated with the '/*' broadcaster:
```java
       // Broadcaster periodically
        BroadcasterFactory.getDefault().lookup("/*").scheduleFixedBroadcast(
          new Callable<String>() {
            private int count =0;
            @Override
            public String call() throws Exception {
                return " Server Push " + count++;
            }
        }, 10, TimeUnit.SECONDS)
```
The BroadcasterFactory.getDefault() is static, so you can always invoke it from anywhere in your application. 