## Configuring pom.xml
To install The Atmosphere Framework, you first need to install [Maven](), and add the following dependency in your pom.xml
```xml
            <dependency>
                <groupId>org.atmosphere</groupId>
                <artifactId>atmosphere-runtime</artifactId>
                <version>${atmosphere-version}</version>
            </dependency>
```
where atmosphere version can be 0.9.x or 1.0.0. If you are planning to use the Jersey extension, just add
```xml
            <dependency>
                <groupId>org.atmosphere</groupId>
                <artifactId>atmosphere-jersey</artifactId>
                <version>${atmosphere-version}</version>
            </dependency>
```
For GWT,
```xml
            <dependency>
                <groupId>org.atmosphere</groupId>
                <artifactId>atmosphere-gwt</artifactId>
                <version>${atmosphere-version}</version>
            </dependency>
```
The same pattern apply for [Atmosphere's PlugIn extension](https://github.com/Atmosphere/atmosphere/wiki/Atmosphere-PlugIns-and-Extensions).

## Configuring web.xml
Next you need to decide how you want to install Atmosphere, e.g using the Servlet named [AtmosphereServlet](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/cpr/AtmosphereServlet.html), using the Servlet's Filter [AtmosphereFilter](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/cpr/AtmosphereFilter.html) or by embedding the [AtmosphereFramework](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/cpr/AtmosphereFramework.html) class. 
### AtmosphereServlet
The AtmosphereServlet is defined as:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<web-app version="2.5" xmlns="http://java.sun.com/xml/ns/javaee"
         xmlns:j2ee="http://java.sun.com/xml/ns/javaee"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://java.sun.com/xml/ns/j2ee    http://java.sun.com/xml/ns/j2ee/web-app_2.5.xsd">

    <description>AtmosphereServlet</description>
    <display-name>AtmosphereServlet</display-name>
    <servlet>
        <description>AtmosphereServlet</description>
        <servlet-name>AtmosphereServlet</servlet-name>
        <servlet-class>org.atmosphere.cpr.AtmosphereServlet</servlet-class>
        <!-- If you want to use Servlet 3.0 -->
        <async-supported>true</async-supported>
        <!-- List of init-param --> 
    </servlet>
    <servlet-mapping>
        <servlet-name>AtmosphereServlet</servlet-name>
        <!-- Any mapping -->
        <url-pattern>/*</url-pattern>
    </servlet-mapping>
</web-app>
```
The available init-param are described in that [document](https://github.com/Atmosphere/atmosphere/wiki/Configuring-Atmosphere-using-the-web.xml-or-atmosphere.xml).
### AtmosphereFilter
The AtmosphereFilter
<font color="green">**only supports Servlet 3.0 WebServer, Jetty and GlassFish.**</font> <br />
<font color="red">WebLogic and Tomcat **are not** supported.</font>  

The AtmosphereFilter is defined as:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<web-app version="2.5" xmlns="http://java.sun.com/xml/ns/javaee"
         xmlns:j2ee="http://java.sun.com/xml/ns/javaee"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://java.sun.com/xml/ns/j2ee    http://java.sun.com/xml/ns/j2ee/web-app_2.5.xsd">

    <description>AtmosphereFilter</description>
    <display-name>AtmosphereFilter</display-name>
    <filter>
        <description>AtmosphereFilter</description>
        <filter-name>AtmosphereFilter</filter-name>
        <filter-class>org.atmosphere.cpr.AtmosphereFilter</filter-class>
        <!-- List of init-param --> 
    </filter>
    <filter-mapping>
        <filter-name>AtmosphereFilter</filter-name>
        <!-- Any mapping -->
        <url-pattern>/*</url-pattern>
    </filter-mapping>
</web-app>
```
The available init-param are described in that [document](https://github.com/Atmosphere/atmosphere/wiki/Configuring-Atmosphere-using-the-web.xml-or-atmosphere.xml).
### Embedding AtmosphereFramework
The AtmosphereFramework class can be used to embed Atmosphere into another framework or application. As simple as
```java
   AtmosphereFramework f = new AtmosphereFramework();
   f.init();

   // When request comes in:
   f.doCometSupport(AtmosphereRequest, AtmosphereResponse);
```
### Configuring your application
If you are using Atmosphere Runtime, you can configure your application using an atmosphere.xml or web.xml's init-param, or use Atmosphere's Annotation. The available annotations are:

#### Using annotation
First, add in your pom.xml
```xml
        <dependency>
            <groupId>eu.infomas</groupId>
            <artifactId>annotation-detector</artifactId>
            <version>3.0.1</version>
        </dependency>
```
Next, define the following in your web/application.xml
```xml
        <init-param>
            <param-name>org.atmosphere.cpr.packages</param-name>
            <param-value>you.class.package</param-value>
        </init-param>
```
The available annotations are:
* [AtmosphereHandlerService](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/config/service/AtmosphereHandlerService.html) : At least on class must be annotated with this annotation if you are using AtmosphereServlet. The class must implements the [AtmosphereHandler](https://github.com/Atmosphere/atmosphere/wiki/Getting-Started-with-AtmosphereHandler,-WebSocket-and-Long-Polling) interface. See this tutorial for more information. 
* [BroadcasterCacheService](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/config/service/BroadcasterCacheService.html) : If you are planning to support your own [BroadcasterCache](https://github.com/Atmosphere/atmosphere/wiki/Understanding-BroadcasterCache) implementation, use this annotation to tell Atmosphere to use it.
* [BroadcasterFilterService](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/config/service/BroadcasterFilterService.html) : If you want to add [BroadcastFilter](https://github.com/Atmosphere/atmosphere/wiki/Understanding-BroadcastFilter) to your application, annotate them using this annotation.
* [BroadcasterService](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/config/service/BroadcasterService.html) : If you are planning to support your own [Broadcaster](https://github.com/Atmosphere/atmosphere/wiki/Understanding-Broadcaster) implementation, use this annotation to tell Atmosphere to use it.
* [MeteorService](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/config/service/MeteorService.html) : At least on class must be annotated with this annotation if you are using Atmosphere as as MeteorServlet. This class will install [Meteor](https://github.com/Atmosphere/atmosphere/wiki/Getting-Started-with-Meteor,-WebSocket-and-Long-Polling) automatically. 
* [WebSocketHandlerService](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/config/service/WebSocketHandlerService.html) : If you want to write pure [WebSocket]() application.
* [WebSocketProtocolService](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/config/service/WebSocketProtocolService.html) : If you want to write your own [WebSocketProtocol]() support for Atmosphere.
* [AtmosphereInterceptor](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/config/service/AtmosphereInterceptorService.html) : Install [AtmosphereInterceptor](https://github.com/Atmosphere/atmosphere/wiki/Using-AtmosphereInterceptor-to-customize-Atmosphere-Framework-Dispatch-Mechanism/_edit)
* [AsyncSupportListenerService](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/config/service/AsyncSupportListenerService.html) : You can install a [global events listener](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/cpr/AsyncSupportListener.html) using that annotation. Read this [document](https://github.com/Atmosphere/atmosphere/wiki/Configuring-Atmosphere-Listener) for more information.

#### Using atmosphere.xml
You can configure Atmosphere using an atmosphere.xml file located under META_INF/. The atmopshere.xml file takes the form of:
```xml
<atmosphere-handlers>
    <atmosphere-handler support-session="false"
                        context-root="PATH"
                        class-name="An AtmosphereHandler class name">
        <property name="servletClassName" value=""/>
        <applicationConfig> ... </applicationConfig>
    </atmosphere-handler>
</atmosphere-handlers>
```
See this [page](https://github.com/Atmosphere/atmosphere/wiki/Configuring-Atmosphere-using-the-web.xml-or-atmosphere.xml) for more information about available applicationConfig.

#### Using web.xml
You can configure Atmosphere via several Servlet's init-param value. See this [page](https://github.com/Atmosphere/atmosphere/wiki/Configuring-Atmosphere-using-the-web.xml-or-atmosphere.xml) for more information about available init-param.

