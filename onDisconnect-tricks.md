When the browser is closing the connection, it is possible, on the server side, to get notified and take appropriate steps. An application just have to register an [AtmosphereResourceEventListener](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/cpr/AtmosphereResourceEventListener.html) and implements the logic inside the onDisconnect method:

```java
public class MyDisconnectListener extends AtmosphereResourceEventListenerAdapter {
    /**
     * {@inheritDoc}
     */
    @Override
    public void onDisconnect(AtmosphereResourceEvent event) {
        logger.trace("", event);
    }
}
```
There are some restrictions:
* If your application is using the BlockingIOCometSupport (Tomcat's default connector), onDisconnect will not be called.
* If you are using Jetty (all version), onDisconnect will not be called.

The workaround, for those restrictions, it to fake detection by adding, win web/application.xml
```xml
        <init-param>
            <param-name>org.atmosphere.cpr.CometSupport.maxInactiveActivity</param-name>
            <param-value>30000</param-value>
        </init-param>
```
That will check if an connection has been idle more than 30 seconds and close it, like the disconnect detection would have done.

If you are using Atmosphere 1.0.12 and up, see also [this page](https://github.com/Atmosphere/atmosphere/wiki/Detecting-Browser-close's-situation-when-using-long-polling)