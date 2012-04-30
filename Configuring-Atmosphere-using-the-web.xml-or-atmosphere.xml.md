The following elements can be utilized to configure your Atmosphere's application via your web.xml or your atmosphere.xml. 

## web.xml
```xml
<init-param>
    <param-name>NAME</param-name>
    <param-value>VALUE</param-value>
</init-param>
```
## atmosphere.xml
```xml
<applicationConfig>
    <param-name>NAME</param-name>
    <param-value>VALUE</param-value>
</applicationConfig>
```

***
### org.atmosphere.atmosphereDotXml [default = "WEB-INF/atmosphere.xml]
the location of the atmosphere.xml file.
### org.atmosphere.jersey.servlet-mapping [default = "/"]
The path that will be used to map request to Jersey
### org.atmosphere.useBlocking [default = "false"]
 Set Atmosphere to use the BlockingIOCometSupport, e.g blocking I/O
### org.atmosphere.useNative [default = "true"]
Set Atmosphere to use the container native Comet support
### org.atmosphere.useWebSocket [default = "true"]
Force Atmosphere to use WebSocket
### org.atmosphere.useStream [default = "false"]
Force Atmosphere to use stream when writing bytes.
### org.atmosphere.cpr.broadcasterFactory [default = "org.atmosphere.cpr.DefaultBroadcasterFactory"]
The default BroadcasterFactory class. Default is [DefaultBroadcasterFactory](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/cpr/DefaultBroadcasterFactory.html)
### org.atmosphere.cpr.broadcasterClass [default = "org.atmosphere.cpr.DefaulBroadcaster"]
The default Broadcaster class to use. Default is [DefaultBroadcaster](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/cpr/DefaultBroadcaster.html)
### org.atmosphere.cpr.broadcasterCacheClass [default = "none"]
The default BroadcasterCache class.
### org.atmosphere.cpr.asyncSupport [default = "the one detected by Atmosphere based on the used WebServer"]
The AsyncSupport class used to support Comet or WebSocket.
### org.atmosphere.cpr.sessionSupport [default = "false"]
Tell Atmosphere to use HttpSession to store its internal object.
### org.atmosphere.resumeOnBroadcast [default = "false"]
Force Atmosphere to invoke [AtmosphereResource#resume()](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/cpr/AtmosphereResource.html#resume()) after the first Broadcaster#broadcast(Object)} invokation.
### org.atmosphere.cpr.noCacheHeaders [default = "false"]
Tell Atmosphere to not write the no-cache header.
### org.atmosphere.cpr.dropAccessControlAllowOriginHeader [default = "false"]
Tell Atmosphere to not write the access-control header. 
### org.atmosphere.cpr.broadcasterLifeCyclePolicy [default = "NEVER"]
The [BroadcasterLifeCyclePolicy](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/cpr/BroadcasterLifeCyclePolicy.html) policy to use
### org.atmosphere.websocket.WebSocketProtocol [default = "org.atmosphere.websocket.protocol.SimpleWebSocketProtocol"]
Tell Atmosphere the [WebSocketProcessor](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/websocket/WebSocketProcessor.html) to use. Default is [SimpleWebSocketProtocol](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/websocket/protocol/SimpleHttpProtocol.html)
### org.atmosphere.websocket.messageContentType [default = 'application/json"]
Tell Atmosphere the content-type to use when a WebSocket message is dispatched as an AtmosphereRequest to another framework (ex: Wicket, Jersey)
### org.atmosphere.websocket.messageMethod [default = "POST"]
Tell Atmosphere the method to use when a WebSocket message is dispatched as an AtmosphereRequest
### org.atmosphere.websocket.maxIdleTime [default = "600000"]
Tell Atmosphere how long a WebSocket connection can stay idle. Default is 5 minutes
### org.atmosphere.websocket.bufferSize [default = "8192"]
Tell Atmosphere the WebSocket write buffer size. 
### org.atmosphere.websocket.pathDelimiter [default = ""]
Tell Atmosphere the path delimiter to use when parsing a WebSocket message.
### org.atmosphere.websocket.maxTextMessageSize [default = "-1"]
Set the WebSocket mas text size: size < 0 No aggregation of frames to messages, >=0 max size of text frame aggregation buffer in characters
### org.atmosphere.websocket.maxBinaryMessageSize [default = "-1"]
Set the WebSocket mas text size: size<0 No aggregation of frames to messages, >=0 max size of text frame aggregation buffer in characters
### org.atmosphere.cpr.AtmosphereResource [default = "org.atmosphere.cpr.AtmosphereResourceImpl"]
The Atmosphere resource to use.
### org.atmosphere.cpr.broadcastFilterClasses [default = ""]
A list of [BroadcastFilter](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/cpr/BroadcastFilter.html) separated with coma that will be added to every new [Broadcaster](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/cpr/Broadcaster.html)
### org.atmosphere.cpr.AtmosphereServlet.resumeAndKeepAlive [default = delegate to WebServer]
A request attribute used to tell {@link AsyncSupport} implementation to keep alive the connection or not. Default is to delegate the talk to the underlying WebServer.
### org.atmosphere.cpr.AtmosphereServlet.resumedOnTimeout [default = "false"]
 A request attribute telling a {@link AsyncSupport} if the AtmosphereResource was resumed on timeout or by an application. This attribute is for WebServer that doesn't support times out (like Jetty 6)
### org.atmosphere.disableOnStateEvent [default = "false"]
Disable invoking [AtmosphereHandler#onStateChange](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/cpr/AtmosphereHandler.html#onStateChange(org.atmosphere.cpr.AtmosphereResourceEvent)) when the connection times out or get cancelled.
### org.atmosphere.cpr.CometSupport.maxInactiveActivity [default = "-1"]
The maximum time, in mili second, a connection gets idle. This properly can be used with Jetty and BlockingIOCometSupport. Other WebServer supports detection of idle connection (idle or remotely closed) should not use that property.
### org.atmosphere.cpr.Trackable [default = "false"]
Enable the [Trackable]() mechanism
### org.atmosphere.cpr.allowQueryStreamAsPostOrGet [default = "true"]
Allow query string to be decoded and passed as request's header as well as query string.
### org.atmosphere.cpr.padding [default = "ATMOSPHERE"]
Configure the padding used when streaming is used. Value can be atmosphere or whitespace. Default is ATMOSPHERE  [AtmosphereResourceImpl#createStreamingPadding(String)](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/cpr/AtmosphereResourceImpl.html#createStreamingPadding(java.lang.String))
### org.atmosphere.cpr.broadcaster.shareableThreadPool [default = "false"]
Configure Broadcaster to share the same java.util.concurrent.ExecutorService amongs them.
### org.atmosphere.cpr.broadcaster.maxProcessingThreads [default = "unbounded"]
The maximum number of Thread created when processing broadcast operations [BroadcasterConfig#setExecutorService(java.util.concurrent.ExecutorService)](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/cpr/BroadcasterConfig.html#setExecutorService(java.util.concurrent.ExecutorService))
###org.atmosphere.cpr.broadcaster.maxAsyncWriteThreads [default = "unbounded"]
The maximum number of Thread created when writing requests [BroadcasterConfig#setAsyncWriteService(java.util.concurrent.ExecutorService)](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/cpr/BroadcasterConfig.html#setAsyncWriteService(java.util.concurrent.ExecutorService))
### org.atmosphere.cpr.maxBroadcasterLifeCyclePolicyIdleTime [default = "300000"]
BroadcasterLifecycle max idle time before executing. Default is 5 minutes.
### org.atmosphere.cpr.recoverFromDestroyedBroadcaster [default = "true"]
Recover from a Broadcaster that has been destroyed and needs to be re-used. Default is true.
### org.atmosphere.cpr.AtmosphereHandler [default = ""]
Tell Atmosphere which AtmosphereHandler should be used. You can do the same using atmosphere.xml.
### org.atmosphere.cpr.AtmosphereHandler.contextRoot [default = "/"]
The AtmosphereHandler defined using the property will be mapped to that value. Same as atmosphere.xml
### org.atmosphere.servlet [default = ""]
The Servlet's name to which Atmosphere will dispatch [Meteor](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/cpr/Meteor.html) to
### org.atmosphere.filter [default = ""]
The Filter's name to which Atmosphere will dispatch [Meteor](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/cpr/Meteor.html) to
### org.atmosphere.mapping [default = "/*"]
The Servlet's mapping value to the org.atmosphere.servlet
### org.atmosphere.filter.name [default is "/*"] 
The Filter's mapping value to the org.atmosphere.filter
### org.atmosphere.cpr.BroadcasterCache.strategy [default = "afterFilter"]
Define when a broadcasted message is cached. Value can be 'beforeFilter' or 'afterFilter'. Default is afterFilter
### org.atmosphere.jersey.supportLocationHeader [default = "false"]
Support the Jersey location header for resuming. WARNING: this can cause memory leak if the connection is never
### org.atmosphere.websocket.bannedVersion [default = ""]
WebSocket version to exclude and downgrade to comet. Version are separated by comma. Use this property with the [WebSocketHandshakeFilter](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/websocket/WebSocketHandshakeFilter.html)
### org.atmosphere.container.TomcatCometSupport.discardEOF [default = "true"]
Prevent Tomcat from closing connection when inputStream#read() reach the end of the stream, as documented in the tomcat documentation
### org.atmosphere.websocket.supportBlob [default = "false"]
Let Jetty send blob instead of String
### org.atmosphere.cpr.recycleAtmosphereRequestResponse [default = "false"]
Recycle (make them unusable) AtmosphereRequest/Response after wrapping a WebSocket message and delegating it to a Container
### org.atmosphere.cpr.atmosphereHandlerPath [default = "/WEB-INF/classes"
The location of classes implementing the AtmosphereHandler interface. Default to "/WEB-INF/classes".
### org.atmosphere.jersey.containerResponseWriterClass [default = ""]
Jersey's ContainerResponseWriter.
### org.atmosphere.websocket.WebSocketProtocol.executeAsync [default = "true"]
Execute the [WebSocketProtocol#dispatch](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/websocket/WebSocketProcessor.html#dispatch(org.atmosphere.cpr.AtmosphereRequest)) asynchronously.
### org.atmosphere.cpr.defaultContextType [default = "text/plain"]
The default content-type value used when Atmosphere requires one and none are specified. Default is text/plain.