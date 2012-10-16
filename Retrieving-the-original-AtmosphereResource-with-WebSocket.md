_This content has been merged into [Understanding AtmosphereResource](https://github.com/Atmosphere/atmosphere/wiki/Understanding-AtmosphereResource)_

To support WebSocket the same way as other transport, Atmosphere, by default, creates an AtmosphereResource for the handshake operation, and new AtmosphereResource every time a new websocket message is received. In case your application needs to retrieve the original one, e.g the one used for the handshake, just using the following attribute from any AtmosphereRequest:
```java
   String uuid = (String) request
        .getAttribute(ApplicationConfig.SUSPENDED_ATMOSPHERE_RESOURCE_UUID);
   AtmosphereResource resource = AtmosphereResourceFactory
         .getDefault().find(uuid);
```
