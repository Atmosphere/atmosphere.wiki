### This page is for Atmosphere 1.0.x ONLY. For 2.0, [see](https://github.com/Atmosphere/atmosphere/wiki/Using-Atmosphere-Annotations-for-Building-Application)

### Configuring your application
If you are using Atmosphere Runtime, you can configure your application using an atmosphere.xml or web.xml's init-param, or use Atmosphere's Annotation. The available annotations are:

#### Using annotation
First, add in your pom.xml if you are using Atmosphere 1.0.x. Not needed with 1.1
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
            <param-value>your.class.package</param-value>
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
* [AtmosphereInterceptor](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/config/service/AtmosphereInterceptorService.html) : Install [AtmosphereInterceptor](https://github.com/Atmosphere/atmosphere/wiki/Using-AtmosphereInterceptor-to-customize-Atmosphere-Framework-Dispatch-Mechanism)
* [AsyncSupportListenerService](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/config/service/AsyncSupportListenerService.html) : You can install a [global events listener](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/cpr/AsyncSupportListener.html) using that annotation. Read this [document](https://github.com/Atmosphere/atmosphere/wiki/Configuring-Atmosphere-Listener) for more information.
* [ManagedService](https://github.com/Atmosphere/atmosphere/blob/master/modules/cpr/src/main/java/org/atmosphere/config/service/ManagedService.java#L35) A Meta Annotation which install a BroadcasterCache and several AtmosphereInterceptor.