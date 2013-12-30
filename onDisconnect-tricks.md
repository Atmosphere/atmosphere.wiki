When the browser is closing the connection, it is possible, on the server side, to get notified and take appropriate steps. An application just has to register an [AtmosphereResourceEventListener](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/cpr/AtmosphereResourceEventListener.html) or [WebSocketEventListener](http://atmosphere.github.io/atmosphere/apidocs/org/atmosphere/websocket/WebSocketEventListenerAdapter.html ) and implement the logic inside the onDisconnect method:

```java
// resource is an instance of AtmosphereResource
resource.addListener( new AtmosphereResourceEventListenerAdapter () {
    /**
     * {@inheritDoc}
     */
    @Override
    public void onDisconnect(AtmosphereResourceEvent event) {
        logger.trace("", event);
        if (event.isCancelled()) {
             // Unexpected closing. The client didn't send the close message when request.enableProtocol
        } else if (event.isClosedByClient()) {
            // atmosphere.js has send the close message. 
            // This API is only with 1.1 and up
        }
    }
}
```
There are some restrictions for event.isCancelled():
* If your application is using the BlockingIOCometSupport (Tomcat's 7 and less default connector), onDisconnect will not be called. You must use an NIO based connector.
* If you are using Jetty (all versions), onDisconnect will not be called when there is an unexpected network outage or when the browser hasn't sent the close message.

#### WIFI, Network Outage and WebSocket
If you are using a browser running on a mobile/embedded device, e.g Chrome on iOS, if you turn off your WIFI connection (manually or if you lose it), the server won't be able to detect the disconnection. In that case, you can set the `org.atmosphere.websocket.maxIdleTime` init-param, which will close the underlying connection after the idle time expires:

```xml
        <init-param>
            <param-name>org.atmosphere.websocket.maxIdleTime</param-name>
            <param-value>30000</param-value>
        </init-param>
```
If you need to support other transports as well, it is recommended to use the property defined below.

#### With Atmosphere 2.1.x
Install the [IdleResourceInterceptor]() and set the idle time using:
```xml
        <init-param>
            <param-name>org.atmosphere.cpr.CometSupport.maxInactiveActivity</param-name>
            <param-value>30000</param-value>
        </init-param>
```

#### With Atmosphere 2.0.x
The workaround, for those restrictions, is to fake detection by adding, in web/application.xml
```xml
        <init-param>
            <param-name>org.atmosphere.cpr.CometSupport.maxInactiveActivity</param-name>
            <param-value>30000</param-value>
        </init-param>
```

That will check if a connection has been idle more than 30 seconds and close it, like the disconnect detection would have done.

If you are using Atmosphere 1.0.12 and up, see [Detecting Browser close's situation when using long polling](https://github.com/Atmosphere/atmosphere/wiki/Detecting-Browser-close's-situation-when-using-long-polling)