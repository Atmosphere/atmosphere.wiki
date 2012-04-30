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
###Tell Atmosphere the path delimiter to use when a WebSocket message contains the path as it first line. The
     * value is used to create a HttpServletRequest.
     */
    String WEBSOCKET_PATH_DELIMITER = "org.atmosphere.websocket.pathDelimiter";
    /**
     * Set the WebSocket mas text size: size<0 No aggregation of frames to messages, >=0 max size of text frame aggregation buffer in characters
     */
    String WEBSOCKET_MAXTEXTSIZE = "org.atmosphere.websocket.maxTextMessageSize";
    /**
     * Set the WebSocket mas text size: size<0 No aggregation of frames to messages, >=0 max size of text frame aggregation buffer in characters
     */
    String WEBSOCKET_MAXBINARYSIZE = "org.atmosphere.websocket.maxBinaryMessageSize";
    /**
     * The Atmosphere resource to use.
     */
    String ATMOSPHERE_RESOURCE = AtmosphereResource.class.getName();
    /**
     * A list of {@link BroadcastFilter} separated with coma that will be added to every new {@link Broadcaster}
     */
    String BROADCAST_FILTER_CLASSES = ApplicationConfig.class.getPackage().getName() + ".broadcastFilterClasses";
    /**
     * A request attribute used to tell {@link AsyncSupport} implementation to keep alive the connection or not. Default is to delegate the talk to the underlying WebServer.
     */
    String RESUME_AND_KEEPALIVE = "org.atmosphere.cpr.AtmosphereServlet.resumeAndKeepAlive";
    /**
     * A request attribute telling a {@link AsyncSupport} if the AtmosphereResource was resumed on timeout or by an application. This attribute is for WebServer that doesn't support times out (like Jetty 6)
     */
    String RESUMED_ON_TIMEOUT = "org.atmosphere.cpr.AtmosphereServlet.resumedOnTimeout";
    /**
     * Disable invoking {@link org.atmosphere.cpr.AtmosphereHandler#onStateChange(org.atmosphere.cpr.AtmosphereResourceEvent)} when the connection times out or get cancelled
     */
    String DISABLE_ONSTATE_EVENT = "org.atmosphere.disableOnStateEvent";
    /**
     * The maximum time, in milisecond, a connection gets idle. This properly can be used with Jetty and BlockingIOCometSupport. Other WebServer supports detection of idle connection (idle or remotely closed)
     */
    String MAX_INACTIVE = "org.atmosphere.cpr.CometSupport.maxInactiveActivity";
    /**
     * Support {@link Trackable} by default and create instance of those objects on the fly
     */
    String SUPPORT_TRACKABLE = ApplicationConfig.class.getPackage().getName() + ".Trackable";
    /**
     * Allow query string as set as request's header.
     */
    String ALLOW_QUERYSTRING_AS_REQUEST = ApplicationConfig.class.getPackage().getName() + ".allowQueryStreamAsPostOrGet";
    /**
     * Configure the padding used when streaming is used. Value can be atmosphere or whitespace. Default is ATMOSPHERE {@link org.atmosphere.cpr.AtmosphereResourceImpl#createStreamingPadding(String)} ()}
     */
    String STREAMING_PADDING_MODE = ApplicationConfig.class.getPackage().getName() + ".padding";
    /**
     * Configure {@link Broadcaster} to share the same {@link java.util.concurrent.ExecutorService} instead among them. Default is false.
     */
    String BROADCASTER_SHARABLE_THREAD_POOLS = ApplicationConfig.class.getPackage().getName() + ".broadcaster.shareableThreadPool";
    /**
     * The maximum number of Thread created when processing broadcast operations {@link BroadcasterConfig#setExecutorService(java.util.concurrent.ExecutorService)}
     */
    String BROADCASTER_MESSAGE_PROCESSING_THREADPOOL_MAXSIZE = ApplicationConfig.class.getPackage().getName() + ".broadcaster.maxProcessingThreads";
    /**
     * The maximum number of Thread created when writing requests {@link BroadcasterConfig#setAsyncWriteService(java.util.concurrent.ExecutorService)}
     */
    String BROADCASTER_ASYNC_WRITE_THREADPOOL_MAXSIZE = ApplicationConfig.class.getPackage().getName() + ".broadcaster.maxAsyncWriteThreads";
    /**
     * BroadcasterLifecycle max idle time before executing. Default is 5 minutes
     */
    String BROADCASTER_LIFECYCLE_POLICY_IDLETIME = ApplicationConfig.class.getPackage().getName() + ".maxBroadcasterLifeCyclePolicyIdleTime";
    /**
     * Recover from a {@link Broadcaster} that has been destroyed. Default is true.
     */
    String RECOVER_DEAD_BROADCASTER = ApplicationConfig.class.getPackage().getName() + ".recoverFromDestroyedBroadcaster";
    /**
     * Tell Atmosphere which AtmosphereHandler should be used. You can do the same using atmosphere.xml
     */
    String ATMOSPHERE_HANDLER = AtmosphereHandler.class.getName();
    /**
     * The AtmosphereHandler defined using the property will be mapped to that value. Same as atmosphere.xml
     */
    String ATMOSPHERE_HANDLER_MAPPING = AtmosphereHandler.class.getName() + ".contextRoot";
    /**
     * The Servlet's name where {@link Meteor} will be available
     */
    String SERVLET_CLASS = "org.atmosphere.servlet";
    /**
     * The Filter's name where {@link Meteor} will be available
     */
    String FILTER_CLASS = "org.atmosphere.filter";
    /**
     * The Servlet's mapping value to the SERVLET_CLASS
     */
    String MAPPING = "org.atmosphere.mapping";
    /**
     * The Servlet's mapping value to the FILTER_CLASS
     */
    String FILTER_NAME = "org.atmosphere.filter.name";
    /**
     * Define when a broadcasted message is cached. Value can be 'beforeFilter' or 'afterFilter'. Default is afterFilter
     */
    String BROADCASTER_CACHE_STRATEGY = BroadcasterCache.class.getName() + ".strategy";
    /**
     * Support the Jersey location header for resuming. WARNING: this can cause memory leak if the connection is never
     * resumed.
     */
    String SUPPORT_LOCATION_HEADER = "org.atmosphere.jersey.supportLocationHeader";
    /**
     * WebSocket version to exclude and downgrade to comet. Version are separated by comma
     */
    String WEB_SOCKET_BANNED_VERSION = "org.atmosphere.websocket.bannedVersion";
    /**
     * Prevent Tomcat from closing connection when inputStream#read() reach the end of the stream, as documented in
     * the tomcat documentation
     */
    String TOMCAT_CLOSE_STREAM = "org.atmosphere.container.TomcatCometSupport.discardEOF";
    /**
     * Let Jetty send blob instead of String
     */
    String WEBSOCKET_BLOB = "org.atmosphere.websocket.supportBlob";
    /**
     * Recycle (make them unusable) AtmosphereRequest/Response after wrapping a WebSocket message and delegating it to
     * a Container
     */
    String RECYCLE_ATMOSPHERE_REQUEST_RESPONSE = ApplicationConfig.class.getPackage().getName() + "recycleAtmosphereRequestResponse";
    /**
     * The location of classes implementing the {@link AtmosphereHandler} interface. Default to "/WEB-INF/classes".
     */
    String ATMOSPHERE_HANDLER_PATH = ApplicationConfig.class.getPackage().getName() + ".atmosphereHandlerPath";
    /**
     * Jersey's ContainerResponseWriter.
     */
    String JERSEY_CONTAINER_RESPONSE_WRITER_CLASS = "org.atmosphere.jersey.containerResponseWriterClass";
    /**
     * Execute the {@link WebSocketProtocol#onMessage(org.atmosphere.websocket.WebSocket, byte[], int, int)}
     */
    String WEBSOCKET_PROTOCOL_EXECUTION = WebSocketProtocol.class.getName() + ".executeAsync";
    /**
     * The default content-type value used when Atmosphere requires one. Default is text/plain.
     */
    String DEFAULT_CONTENT_TYPE = ApplicationConfig.class.getPackage().getName() + ".defaultContextType";