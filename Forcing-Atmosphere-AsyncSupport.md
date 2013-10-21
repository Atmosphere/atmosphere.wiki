In case your application's contains both Tomcat and Jetty runtime, Atmosphere may fail to detect the proper [AsyncSupport](http://atmosphere.github.io/atmosphere/apidocs/org/atmosphere/cpr/AsyncSupport.html) class. To fix the issue, just add in your web/application.xml
```xml
        <init-param>
            <param-name>org.atmosphere.cpr.asyncSupport</param-name>
            <param-value>org.atmosphere.container.*</param-value>
        </init-param>
```
available value are listed [here](http://atmosphere.github.io/atmosphere/apidocs/org/atmosphere/container/package-frame.html)
For example, enabling Jetty 7/8
```xml
        <init-param>
            <param-name>org.atmosphere.cpr.asyncSupport</param-name>
            <param-value>org.atmosphere.container.Jetty7CometSupport</param-value>
        </init-param>
```