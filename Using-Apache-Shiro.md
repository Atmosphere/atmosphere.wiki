To use Apache Shiro with Atmosphere, you need to install the [Shiro]() interceptor in web/application.xml
```xml
        <init-param>
            <param-name>org.atmosphere.cpr.AtmosphereInterceptors</param-name>
            <param-value>org.atmosphere.interceptor.ShiroInterceptor</param-value>
        </init-param>
```
You can also intall it using the [@ManagedService](http://atmosphere.github.io/atmosphere/apidocs/org/atmosphere/config/service/ManagedService.html#interceptors()), [@WebSocketHandlerService](http://atmosphere.github.io/atmosphere/apidocs/org/atmosphere/config/service/WebSocketHandlerService.html#interceptors()), [@MeteorService](http://atmosphere.github.io/atmosphere/apidocs/org/atmosphere/config/service/MeteorService.html#interceptors()) or [@AtmosphereHandlerService](http://atmosphere.github.io/atmosphere/apidocs/org/atmosphere/config/service/AtmosphereHandlerService.html#interceptors())