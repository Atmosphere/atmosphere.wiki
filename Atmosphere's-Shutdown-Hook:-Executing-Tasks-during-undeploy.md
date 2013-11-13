Sometimes an application needs to execute some task when Atmosphere is undeployed. To achieve such task with Atmosphere, just do:
```java
  AtmosphereResource.getAtmosphereConfig().shutdownHook(new ApplicationConfig.ShutdownHook() {
       public void shutdown() {
            ...
       }  
  });
```