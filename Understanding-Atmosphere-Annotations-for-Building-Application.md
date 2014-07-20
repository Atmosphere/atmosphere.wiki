Starting with Atmosphere 2.0, the framework supports the following annotation. For 1.x, please visit [this page](https://github.com/Atmosphere/atmosphere/wiki/Using-Atmosphere-Annotations-for-Building-Application).

### Annotations for building Application.

* [ManagedService](http://atmosphere.github.io/atmosphere/apidocs/org/atmosphere/config/service/ManagedService.html): An annotation to use with plain java object. <font color="green">[Getting Started](https://github.com/Atmosphere/atmosphere/wiki/Getting-Started-with-the-ManagedService-Annotation)</font>
* [MeteorService](http://atmosphere.github.io/atmosphere/apidocs/org/atmosphere/config/service/MeteorService.html): An annotation to use with classes that extends the HttpServlet class and use the [Meteor](http://atmosphere.github.io/atmosphere/apidocs/org/atmosphere/cpr/AtmosphereHandler.html) API. <font color="green">[Getting Started](https://github.com/Atmosphere/atmosphere/wiki/Using-the-MeteorService-Annotation)</font>
* [AtmosphereHandlerService](http://atmosphere.github.io/atmosphere/apidocs/org/atmosphere/config/service/AtmosphereHandlerService.html): An annotation to use with classes implementing with the [AtmosphereHandler](http://atmosphere.github.io/atmosphere/apidocs/org/atmosphere/cpr/AtmosphereHandler.html). <font color="green">[Getting Started](https://github.com/Atmosphere/atmosphere/wiki/Using-the-AtmosphereHandlerService-Annotation)</font>
* [AtmosphereService](http://atmosphere.github.io/atmosphere/apidocs/org/atmosphere/config/service/AtmosphereService.html): An annotation to use with external framework. The annotation can be used to configure Jersey2, PrimeFaces, Wicket, etc. <font color="green">[Getting Started](https://github.com/Atmosphere/atmosphere/wiki/Using-AtmosphereService-Annotation)</font>
* [WebSocketHandlerService](http://atmosphere.github.io/atmosphere/apidocs/org/atmosphere/config/service/WebSocketHandlerService.html): An annotation to use when writing WebSocket only application using [WebSocketHandler](http://atmosphere.github.io/atmosphere/apidocs/org/atmosphere/websocket/WebSocketHandler.html). [Getting Started](https://github.com/Atmosphere/atmosphere/wiki/Using-the-WebSocketHandlerService-Annotation).

### Annotations for configuring Application.

* [AtmosphereInterceptorService](http://atmosphere.github.io/atmosphere/apidocs/org/atmosphere/config/service/AtmosphereInterceptorService.html): Install an [AtmosphereInterceptor](http://atmosphere.github.io/atmosphere/apidocs/org/atmosphere/cpr/AtmosphereInterceptor.html)
* [BroadcasterCacheService](http://atmosphere.github.io/atmosphere/apidocs/org/atmosphere/config/service/BroadcasterCacheService.html): Install a [BroadcasterCache](http://atmosphere.github.io/atmosphere/apidocs/org/atmosphere/cpr/BroadcasterCache.html)
* [BroadcasterCacheInspectorService](http://atmosphere.github.io/atmosphere/apidocs/org/atmosphere/config/service/BroadcasterCacheInspectorService.html): Install a [BroadcasterCacheInspector](http://atmosphere.github.io/atmosphere/apidocs/org/atmosphere/cpr/BroadcasterCacheInspector.html)
* [BroadcasterCacheInspectorService](http://atmosphere.github.io/atmosphere/apidocs/org/atmosphere/config/service/BroadcasterCacheInspectorService.html): Install a [BroadcasterCacheInspector](http://atmosphere.github.io/atmosphere/apidocs/org/atmosphere/cpr/BroadcasterCacheInspector.html)
* [BroadcasterFactoryService](http://atmosphere.github.io/atmosphere/apidocs/org/atmosphere/config/service/BroadcasterFactoryService.html): Install a [BroadcasterFactory](http://atmosphere.github.io/atmosphere/apidocs/org/atmosphere/cpr/BroadcasterFactory.html)
* [BroadcastFilterService](http://atmosphere.github.io/atmosphere/apidocs/org/atmosphere/config/service/BroadcastFilterService.html): Install a [BroadcastFilter](http://atmosphere.github.io/atmosphere/apidocs/org/atmosphere/cpr/BroadcastFilter.html)
* [BroadcastListenerService](http://atmosphere.github.io/atmosphere/apidocs/org/atmosphere/config/service/BroadcastListenerService.html): Install a [BroadcastListener](http://atmosphere.github.io/atmosphere/apidocs/org/atmosphere/cpr/BroadcastListener.html)
* [BroadcasterService](http://atmosphere.github.io/atmosphere/apidocs/org/atmosphere/config/service/BroadcasterService.html): Install a [Broadcaster](http://atmosphere.github.io/atmosphere/apidocs/org/atmosphere/cpr/Broadcaster.html)

### Annotations for extending or replacing Atmosphere's core implementation.

* [AtmosphereAnnotation](https://github.com/Atmosphere/atmosphere/blob/master/modules/cpr/src/main/java/org/atmosphere/config/AtmosphereAnnotation.java): Install your own application's annotation. This annotation is useful for customizing an application or Atmosphere via an annotation. [Getting Started](https://github.com/Atmosphere/atmosphere/wiki/Creating-your-own-Atmosphere-Annotation)
* [AsyncSupportListenerService](http://atmosphere.github.io/atmosphere/apidocs/org/atmosphere/config/service/AsyncSupportListenerService.html): Install an [AsyncSupportListener](http://atmosphere.github.io/atmosphere/apidocs/org/atmosphere/cpr/AsyncSupportListener.html)
* [AsyncSupportService](http://atmosphere.github.io/atmosphere/apidocs/org/atmosphere/config/service/AsyncSupportService.html): Configure the [AsyncSupport](http://atmosphere.github.io/atmosphere/apidocs/org/atmosphere/cpr/AsyncSupport.html) classes associated with this annotation.
* [EndpointServiceMapperService](http://atmosphere.github.io/atmosphere/apidocs/org/atmosphere/config/service/EndpointServiceMapperService.html): Install a [EndpointServiceMapper](http://atmosphere.github.io/atmosphere/apidocs/org/atmosphere/cpr/EndpointServiceMapper.html)
* [WebSocketProcessorService](http://atmosphere.github.io/atmosphere/apidocs/org/atmosphere/config/service/WebSocketProcessorService.html): Install a [WebSocketProcessor](http://atmosphere.github.io/atmosphere/apidocs/org/atmosphere/websocket/WebSocketProcessor.html)
* [WebSocketProtocolService](http://atmosphere.github.io/atmosphere/apidocs/org/atmosphere/config/service/WebSocketProtocolService.html): Install a [WebSocketProtocol](http://atmosphere.github.io/atmosphere/apidocs/org/atmosphere/websocket/WebSocketProtocol.html)


### See also
[Using URI path templates with annotated classes](https://github.com/Atmosphere/atmosphere/wiki/Using-URI-path-templates-with-annotated-classes)