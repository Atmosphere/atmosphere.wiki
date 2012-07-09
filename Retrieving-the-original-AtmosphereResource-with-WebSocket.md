To support WebSocket the same way as other transport, Atmosphere, by default, create an AtmosphereResource for the handshake operation, and new AtmosphereResource every time a new websocket message is received. In case your application needs to retrieve the original one, e.g the one used for the handshake, just using the following attribute from any AtmosphereRequest:
```java
   String uuid = request.getAttribute(FrameworkConfig.WEBSOCKET_ATMOSPHERE_RESOURCE);
   AtmosphereResource resource = AtmosphereResourceFactory.find(uuid);
```
