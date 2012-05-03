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
### org.atmosphere.atmosphereDotXml <font color="green">[default = "WEB-INF/atmosphere.xml]</font>
the location of the atmosphere.xml file.
### org.atmosphere.jersey.servlet-mapping <font color="green">[default = "/"]</font>
The path that will be used to map request to Jersey
### org.atmosphere.useBlocking <font color="green">[default = "false"]</font>
 Set Atmosphere to use the BlockingIOCometSupport, e.g blocking I/O
### org.atmosphere.useNative <font color="green">[default = "true"]</font>
Set Atmosphere to use the container native Comet support
### org.atmosphere.useWebSocket <font color="green">[default = "true"]</font>
Force Atmosphere to use WebSocket
### org.atmosphere.useStream <font color="green">[default = "false"]</font>
Force Atmosphere to use stream when writing bytes.
### org.atmosphere.cpr.broadcasterFactory <font color="green">[default = "org.atmosphere.cpr.DefaultBroadcasterFactory"]</font>
The default BroadcasterFactory class. Default is [DefaultBroadcasterFactory](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/cpr/DefaultBroadcasterFactory.html)
### org.atmosphere.cpr.broadcasterClass <font color="green">[default = "org.atmosphere.cpr.DefaulBroadcaster"]</font>
The default Broadcaster class to use. Default is [DefaultBroadcaster](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/cpr/DefaultBroadcaster.html)
### org.atmosphere.cpr.broadcasterCacheClass <font color="green">[default = "none"]</font>
The default BroadcasterCache class.
### org.atmosphere.cpr.asyncSupport <font color="green">[default = "the one detected by Atmosphere based on the used WebServer"]</font>
The AsyncSupport class used to support Comet or WebSocket.
### org.atmosphere.cpr.sessionSupport <font color="green">[default = "false"]</font>
Tell Atmosphere to use HttpSession to store its internal object.
### org.atmosphere.resumeOnBroadcast <font color="green">[default = "false"]</font>
Force Atmosphere to invoke [AtmosphereResource#resume()](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/cpr/AtmosphereResource.html#resume()) after the first Broadcaster#broadcast(Object)} invocation.
### org.atmosphere.cpr.noCacheHeaders <font color="green">[default = "false"]</font>
Tell Atmosphere to not write the no-cache header.
### org.atmosphere.cpr.dropAccessControlAllowOriginHeader <font color="green">[default = "false"]</font>
Tell Atmosphere to not write the access-control header. 
### org.atmosphere.cpr.broadcasterLifeCyclePolicy <font color="green">[default = "NEVER"]</font>
The [BroadcasterLifeCyclePolicy](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/cpr/BroadcasterLifeCyclePolicy.html) policy to use
### org.atmosphere.websocket.WebSocketProtocol <font color="green">[default = "org.atmosphere.websocket.protocol.SimpleWebSocketProtocol"]</font>
Tell Atmosphere the [WebSocketProcessor](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/websocket/WebSocketProcessor.html) to use. Default is [SimpleWebSocketProtocol](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/websocket/protocol/SimpleHttpProtocol.html)
### org.atmosphere.websocket.messageContentType <font color="green">[default = 'application/json"]</font>
Tell Atmosphere the content-type to use when a WebSocket message is dispatched as an AtmosphereRequest to another framework (ex: Wicket, Jersey)
### org.atmosphere.websocket.messageMethod <font color="green">[default = "POST"]</font>
Tell Atmosphere the method to use when a WebSocket message is dispatched as an AtmosphereRequest
### org.atmosphere.websocket.maxIdleTime <font color="green">[default = "600000"]</font>
Tell Atmosphere how long a WebSocket connection can stay idle. Default is 5 minutes
### org.atmosphere.websocket.bufferSize <font color="green">[default = "8192"]</font>
Tell Atmosphere the WebSocket write buffer size. 
### org.atmosphere.websocket.pathDelimiter <font color="green">[default = ""]</font>
Tell Atmosphere the path delimiter to use when parsing a WebSocket message.
### org.atmosphere.websocket.maxTextMessageSize <font color="green">[default = "-1"]</font>
Set the WebSocket mas text size: size < 0 No aggregation of frames to messages, >=0 max size of text frame aggregation buffer in characters
### org.atmosphere.websocket.maxBinaryMessageSize <font color="green">[default = "-1"]</font>
Set the WebSocket mas text size: size<0 No aggregation of frames to messages, >=0 max size of text frame aggregation buffer in characters
### org.atmosphere.cpr.AtmosphereResource <font color="green">[default = "org.atmosphere.cpr.AtmosphereResourceImpl"]
The Atmosphere resource to use.
### org.atmosphere.cpr.broadcastFilterClasses <font color="green">[default = ""]</font>
A list of [BroadcastFilter](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/cpr/BroadcastFilter.html) separated with coma that will be added to every new [Broadcaster](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/cpr/Broadcaster.html)
### org.atmosphere.cpr.AtmosphereServlet.resumeAndKeepAlive <font color="green">[default = delegate to WebServer]</font>
A request attribute used to tell {@link AsyncSupport} implementation to keep alive the connection or not. Default is to delegate the talk to the underlying WebServer.
### org.atmosphere.cpr.AtmosphereServlet.resumedOnTimeout <font color="green">[default = "false"]</font>
 A request attribute telling a {@link AsyncSupport} if the AtmosphereResource was resumed on timeout or by an application. This attribute is for WebServer that doesn't support times out (like Jetty 6)
### org.atmosphere.disableOnStateEvent <font color="green">[default = "false"]</font>
Disable invoking [AtmosphereHandler#onStateChange](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/cpr/AtmosphereHandler.html#onStateChange(org.atmosphere.cpr.AtmosphereResourceEvent)) when the connection times out or get cancelled.
### org.atmosphere.cpr.CometSupport.maxInactiveActivity <font color="green">[default = "-1"]</font>
The maximum time, in mili second, a connection gets idle. This properly can be used with Jetty and BlockingIOCometSupport. Other WebServer supports detection of idle connection (idle or remotely closed) should not use that property.
### org.atmosphere.cpr.Trackable <font color="green">[default = "false"]</font>
Enable the [Trackable]() mechanism
### org.atmosphere.cpr.allowQueryStreamAsPostOrGet <font color="green">[default = "true"]</font>
Allow query string to be decoded and passed as request's header as well as query string.
### org.atmosphere.cpr.padding <font color="green">[default = "ATMOSPHERE"]</font>
Configure the padding used when streaming is used. Value can be atmosphere or whitespace. Default is ATMOSPHERE  [AtmosphereResourceImpl#createStreamingPadding(String)](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/cpr/AtmosphereResourceImpl.html#createStreamingPadding(java.lang.String))
### org.atmosphere.cpr.broadcaster.shareableThreadPool <font color="green">[default = "false"]</font>
Configure Broadcaster to share the same java.util.concurrent.ExecutorService amongs them.
### org.atmosphere.cpr.broadcaster.maxProcessingThreads <font color="green">[default = "unbounded"]</font>
The maximum number of Thread created when processing broadcast operations [BroadcasterConfig#setExecutorService(java.util.concurrent.ExecutorService)](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/cpr/BroadcasterConfig.html#setExecutorService(java.util.concurrent.ExecutorService))
###org.atmosphere.cpr.broadcaster.maxAsyncWriteThreads <font color="green">[default = "unbounded"]</font>
The maximum number of Thread created when writing requests [BroadcasterConfig#setAsyncWriteService(java.util.concurrent.ExecutorService)](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/cpr/BroadcasterConfig.html#setAsyncWriteService(java.util.concurrent.ExecutorService))
### org.atmosphere.cpr.maxBroadcasterLifeCyclePolicyIdleTime <font color="green">[default = "300000"]</font>
BroadcasterLifecycle max idle time before executing. Default is 5 minutes.
### org.atmosphere.cpr.recoverFromDestroyedBroadcaster <font color="green">[default = "true"]</font>
Recover from a Broadcaster that has been destroyed and needs to be re-used. Default is true.
### org.atmosphere.cpr.AtmosphereHandler <font color="green">[default = ""]</font>
Tell Atmosphere which AtmosphereHandler should be used. You can do the same using atmosphere.xml.
### org.atmosphere.cpr.AtmosphereHandler.contextRoot <font color="green">[default = "/"]</font>
The AtmosphereHandler defined using the property will be mapped to that value. Same as atmosphere.xml
### org.atmosphere.servlet <font color="green">[default = ""]</font>
The Servlet's name to which Atmosphere will dispatch [Meteor](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/cpr/Meteor.html) to
### org.atmosphere.filter <font color="green">[default = ""]</font>
The Filter's name to which Atmosphere will dispatch [Meteor](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/cpr/Meteor.html) to
### org.atmosphere.mapping <font color="green">[default = "/*"]</font>
The Servlet's mapping value to the org.atmosphere.servlet
### org.atmosphere.filter.name <font color="green">[default is "/*"]</font> 
The Filter's mapping value to the org.atmosphere.filter
### org.atmosphere.cpr.BroadcasterCache.strategy <font color="green">[default = "afterFilter"]</font>
Define when a broadcasted message is cached. Value can be 'beforeFilter' or 'afterFilter'. Default is afterFilter
### org.atmosphere.jersey.supportLocationHeader <font color="green">[default = "false"]</font>
Support the Jersey location header for resuming. WARNING: this can cause memory leak if the connection is never
### org.atmosphere.websocket.bannedVersion <font color="green">[default = ""]</font>
WebSocket version to exclude and downgrade to comet. Version are separated by comma. Use this property with the [WebSocketHandshakeFilter](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/websocket/WebSocketHandshakeFilter.html)
### org.atmosphere.container.TomcatCometSupport.discardEOF <font color="green">[default = "true"]</font>
Prevent Tomcat from closing connection when inputStream#read() reach the end of the stream, as documented in the tomcat documentation
### org.atmosphere.websocket.supportBlob <font color="green">[default = "false"]</font>
Let Jetty send blob instead of String
### org.atmosphere.cpr.recycleAtmosphereRequestResponse <font color="green">[default = "false"]</font>
Recycle (make them unusable) AtmosphereRequest/Response after wrapping a WebSocket message and delegating it to a Container
### org.atmosphere.cpr.atmosphereHandlerPath <font color="green">[default = "/WEB-INF/classes"
The location of classes implementing the AtmosphereHandler interface. Default to "/WEB-INF/classes".
### org.atmosphere.jersey.containerResponseWriterClass <font color="green">[default = ""]</font>
Jersey's ContainerResponseWriter.
### org.atmosphere.websocket.WebSocketProtocol.executeAsync <font color="green">[default = "true"]</font>
Execute the [WebSocketProtocol#dispatch](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/websocket/WebSocketProcessor.html#dispatch(org.atmosphere.cpr.AtmosphereRequest)) asynchronously.
### org.atmosphere.cpr.defaultContextType <font color="green">[default = "text/plain"]</font>
The default content-type value used when Atmosphere requires one and none are specified. Default is text/plain.
### org.atmosphere.cpr.useWrappers <font color="green">[default = "false"]</font>
Wrap the AtmosphereRequest/Response within HttpServletRequest/ResponseWrapper.
### org.atmosphere.cpr.AtmosphereInterceptor [default = ""]
A list of [AtmosphereInterceptor](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/cpr/AtmosphereInterceptor.html) to install.