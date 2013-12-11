Sometimes an application needs to execute some task when Atmosphere is deployed and ready to serve request. To achieve such task with Atmosphere, just do:
```java
  AtmosphereResource.getAtmosphereConfig().startupHook(new ApplicationConfig.ShutdownHook() {
       public void startUp() {
            ...
       }  
  });
```