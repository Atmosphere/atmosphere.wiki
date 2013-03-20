In case you want to force Atmosphere to use Servlet 3.0 Async API instead of the "native" Comet or WebSocket support, just add in web.xml
```xml
        <init-param>
            <param-name>org.atmosphere.useNative</param-name>
            <param-value>false</param-value>
        </init-param>
```