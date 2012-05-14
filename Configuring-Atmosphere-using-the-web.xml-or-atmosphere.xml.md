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

<table width=100% height=100%>
<tr>
        <td>Name</td>
        <td>Default Value</td>
        <td>Description</td>
        <td>When to use it</td> 
</tr> 
<tr>
   <td>org.atmosphere.atmosphereDotXml</td>   
   <td>WEB-INF/atmosphere.xml</td>
   <td>the location of the atmosphere.xml file.</td>   
   <td>Set a different path for the atmosphere.xml location</td>
</tr>
<tr>
   <td>org.atmosphere.jersey.servlet-mapping</td>   
   <td>/</td>   
   <td>The path that will be used to map request to Jersey</td>   
   <td>Set to a different path if you want to use a different mapping path/td>
</tr>
<tr>
   <td>org.atmosphere.useBlocking </td>   
   <td>false</td>   
   <td>Set Atmosphere to use the BlockingIOCometSupport, e.g blocking I/O</td>   
   <td>Set it to true if you don't want to use Native Async Support or Servlet 3.0 Async API. Setting this to true means a thread will be blocked when suspending response.</td>
</tr>
<tr>
   <td>org.atmosphere.useNative</td>   
   <td>true</td>   
   <td>Set Atmosphere to use the container native Async support instead of using the Servlet 3.0 Async API</td>   
   <td>Most of the time native Async support perform much better than Servlet 3.0 Async API, so it is recommended to set that value to true</td>
</tr>
<tr>
   <td>org.atmosphere.useWebSocket</td>   
   <td>true</td>   
   <td>Force Atmosphere to use WebSocket Async support.</td>   
   <td>Set it to false to disable WebSocket support</td>
</tr>
<tr>
   <td>org.atmosphere.useStream</td>   
   <td>false</td>   
   <td>Force Atmosphere to use stream when writing bytes. That means AtmosphereRequest.getOutputStream will be called instead of AtmosphereRequest.getWriter</td>   
   <td>If your application only use Stream, set that value to true and make sure you never invoke AtmosphereRequest.getWriter</td>
</tr>
<tr>
   <td>org.atmosphere.cpr.broadcasterFactory</td>   
   <td>org.atmosphere.cpr.DefaultBroadcasterFactory</td>   
   <td>The default BroadcasterFactory class. Default is [DefaultBroadcasterFactory](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/cpr/DefaultBroadcasterFactory.html)</td>   
   <td>Change it if you want to use your own implementation</td>
</tr>
<tr>
   <td>org.atmosphere.cpr.broadcasterClass</td>   
   <td>org.atmosphere.cpr.DefaulBroadcaster</td>   
   <td>The default Broadcaster class to use. Default is [DefaultBroadcaster](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/cpr/DefaultBroadcaster.html)</td>   
   <td>Change it if you want to use your own implementation</td>
</tr>
<tr>
   <td>org.atmosphere.cpr.broadcasterCacheClass</td>   
   <td>none</td>   
   <td>The default BroadcasterCache class.</td>   
   <td>Change it if you want to use your own implementation</td>
</tr>
<tr>
   <td>org.atmosphere.cpr.asyncSupport</td>   
   <td>the one detected by Atmosphere based on the used WebServer</td>   
   <td>The AsyncSupport class used to support Comet or WebSocket.</td>   
   <td>Change it if you want to use your own implementation</td>
</tr>
<tr>
   <td>org.atmosphere.cpr.sessionSupport</td>   
   <td>false</td>   
   <td>Tell Atmosphere to use HttpSession to store its internal object.</td>   
   <td>If you are planning to share Atmosphere's internal object like BroadcasterFactory in a cluster or accross requests, set that value to true so Atmosphere will store those object in the session instead of request's attributes. See the [FrameworkConfig](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/cpr/FrameworkConfig.html) class for a list of internal shareable object.</td>
</tr>
<tr>
   <td>org.atmosphere.resumeOnBroadcast</td>   
   <td>false</td>   
   <td>Force Atmosphere to invoke [AtmosphereResource#resume()](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/cpr/AtmosphereResource.html#resume()) after the first Broadcaster#broadcast(Object)} invocation.</td>   
   <td>Set the value to true if your application is using only long-polling as transport.</td>
</tr>
<tr>
   <td>org.atmosphere.cpr.noCacheHeaders</td>   
   <td>false</td>   
   <td>Tell Atmosphere to not write the [no-cache](http://en.wikipedia.org/wiki/List_of_HTTP_header_fields) HTTP header.</td>   
   <td>Set it to false if your application handles the header itself</td>
</tr>
<tr>
   <td>org.atmosphere.cpr.dropAccessControlAllowOriginHeader</td>   
   <td>false</td>   
   <td>Tell Atmosphere to not write the access-control header.</td>   
   <td>Set it to true if your application will handle itself those headers</td>
</tr>
<tr>
   <td>org.atmosphere.cpr.broadcasterLifeCyclePolicy </td>   
   <td>NEVER</td>   
   <td>The [BroadcasterLifeCyclePolicy](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/cpr/BroadcasterLifeCyclePolicy.html) policy to use</td>   
   <td>Read [this](https://github.com/Atmosphere/atmosphere/wiki/Understanding-Broadcaster) to decide which value to put and prevent OOM</td>
</tr>
<tr>
   <td>org.atmosphere.websocket.WebSocketProtocol</td>   
   <td>org.atmosphere.websocket.protocol.SimpleWebSocketProtocol</td>   
   <td>Tell Atmosphere the [WebSocketProcessor](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/websocket/WebSocketProcessor.html) to use. Default is [SimpleWebSocketProtocol](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/websocket/protocol/SimpleHttpProtocol.html)</td>   
   <td>Change it if you want to use your own implementation</td>
</tr>
<tr>
   <td>org.atmosphere.websocket.messageContentType</td>
   <td>application/json</td>   
   <td>Tell Atmosphere the content-type to use when a WebSocket message is dispatched as an AtmosphereRequest to another framework (ex: Wicket, Jersey)</td>   
   <td>Change it if you want to use your own value</td>
</tr>
<tr>
   <td>org.atmosphere.websocket.messageMethod</td>   
   <td>POST</td>   
   <td>Tell Atmosphere the method to use when a WebSocket message is dispatched as an AtmosphereRequest</td>   
   <td>Change it if you want to use PUT or custom HTTP method</td>
</tr>
<tr>
   <td>org.atmosphere.websocket.maxIdleTime</td>   
   <td>600000</td>   
   <td>Tell Atmosphere how long a WebSocket connection can stay idle. Default is 5 minutes</td>   
   <td>Change it if you want a longer/shorter timeout/td>
</tr>
<tr>
   <td>org.atmosphere.websocket.bufferSize</td>   
   <td>8192</td>   
   <td>Atmosphere the WebSocket write buffer size.</td>   
   <td>Change it if you want a larger/smaller buffer/td>
</tr>
<tr>
   <td>org.atmosphere.websocket.pathDelimiter</td>   
   <td></td>   
   <td>Tell Atmosphere the path delimiter to use when parsing a WebSocket message.</td>   
   <td>By default no delimiter are used. If you plan to write your own custom WebSocket protocol, you can use that value to delimiter message. Make sure you set the same value inside your application's javascript.</td>
</tr>
<tr>
   <td>org.atmosphere.websocket.maxTextMessageSize</td>   
   <td>-1</td>   
   <td>Set the WebSocket mas text size: size < 0 No aggregation of frames to messages, >=0 max size of text frame aggregation buffer in character</td>   
   <td>Change it if you want a larger/smaller buffer/td>
</tr>
<tr>
   <td>org.atmosphere.websocket.maxBinaryMessageSize 
   </td>   
<td>-1   
</td>   
<td>
                 Set the WebSocket mas text size: size<0 No aggregation of frames to messages, >=0 max size of text frame aggregation buffer in characters
   </td>   
<td></td>
</tr>
<tr>
   <td>org.atmosphere.cpr.AtmosphereResource 
   </td>   
<td>org.atmosphere.cpr.AtmosphereResourceImpl   
</td>   
<td>
                 The Atmosphere resource to use.
   </td>   
<td></td>
</tr>
<tr>
   <td>org.atmosphere.cpr.broadcastFilterClasses 
   </td>   
<td>   
</td>   
<td>
                 A list of [BroadcastFilter](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/cpr/BroadcastFilter.html) separated with coma that will be added to every new [Broadcaster](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/cpr/Broadcaster.html)
   </td>   
<td></td>
</tr>
<tr>
   <td>org.atmosphere.cpr.AtmosphereServlet.resumeAndKeepAlive [default = delegate to WebServer]
                 A request attribute used to tell {@link AsyncSupport} implementation to keep alive the connection or not. Default is to delegate the talk to the underlying WebServer.
   </td>   
<td></td>
</tr>
<tr>
   <td>org.atmosphere.cpr.AtmosphereServlet.resumedOnTimeout 
   </td>   
<td>false   
</td>   
<td>
                  A request attribute telling a {@link AsyncSupport} if the AtmosphereResource was resumed on timeout or by an application. This attribute is for WebServer that doesn't support times out (like Jetty 6)
   </td>   
<td></td>
</tr>
<tr>
   <td>org.atmosphere.disableOnStateEvent 
   </td>   
<td>false   
</td>   
<td>
                  Disable invoking [AtmosphereHandler#onStateChange](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/cpr/AtmosphereHandler.html#onStateChange(org.atmosphere.cpr.AtmosphereResourceEvent)) when the connection times out or get cancelled.
   </td>   
<td></td>
</tr>
<tr>
   <td>org.atmosphere.cpr.CometSupport.maxInactiveActivity 
   </td>   
<td>-1   
</td>   
<td>
                  The maximum time, in mili second, a connection gets idle. This properly can be used with Jetty and BlockingIOCometSupport. Other WebServer supports detection of idle connection (idle or remotely closed) should not use that property.
   </td>   
<td></td>
</tr>
<tr>
   <td>org.atmosphere.cpr.Trackable 
   </td>   
<td>false   
</td>   
<td>
                  Enable the [Trackable]() mechanism
   </td>   
<td></td>
</tr>
<tr>
   <td>org.atmosphere.cpr.allowQueryStreamAsPostOrGet 
   </td>   
<td>true   
</td>   
<td>
                  Allow query string to be decoded and passed as request's header as well as query string.
   </td>   
<td></td>
</tr>
<tr>
   <td>org.atmosphere.cpr.padding 
   </td>   
<td>ATMOSPHERE   
</td>   
<td>
                  Configure the padding used when streaming is used. Value can be atmosphere or whitespace. Default is ATMOSPHERE  [AtmosphereResourceImpl#createStreamingPadding(String)](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/cpr/AtmosphereResourceImpl.html#createStreamingPadding(java.lang.String))
   </td>   
<td></td>
</tr>
<tr>
   <td>org.atmosphere.cpr.broadcaster.shareableThreadPool 
   </td>   
<td>false   
</td>   
<td>
                  Configure Broadcaster to share the same java.util.concurrent.ExecutorService amongs them.
   </td>   
<td></td>
</tr>
<tr>
   <td>org.atmosphere.cpr.broadcaster.maxProcessingThreads 
   </td>   
<td>unbounded   
</td>   
<td>
                  The maximum number of Thread created when processing broadcast operations [BroadcasterConfig#setExecutorService(java.util.concurrent.ExecutorService)](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/cpr/BroadcasterConfig.html#setExecutorService(java.util.concurrent.ExecutorService))
###org.atmosphere.cpr.broadcaster.maxAsyncWriteThreads 
   </td>   
<td>unbounded   
</td>   
<td>
                  The maximum number of Thread created when writing requests [BroadcasterConfig#setAsyncWriteService(java.util.concurrent.ExecutorService)](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/cpr/BroadcasterConfig.html#setAsyncWriteService(java.util.concurrent.ExecutorService))
   </td>   
<td></td>
</tr>
<tr>
   <td>org.atmosphere.cpr.maxBroadcasterLifeCyclePolicyIdleTime 
   </td>   
<td>300000   
</td>   
<td>
                  BroadcasterLifecycle max idle time before executing. Default is 5 minutes.
   </td>   
<td></td>
</tr>
<tr>
   <td>org.atmosphere.cpr.recoverFromDestroyedBroadcaster 
   </td>   
<td>true   
</td>   
<td>
                  Recover from a Broadcaster that has been destroyed and needs to be re-used. Default is true.
   </td>   
<td></td>
</tr>
<tr>
   <td>org.atmosphere.cpr.AtmosphereHandler 
   </td>   
<td>   
</td>   
<td>
                  Tell Atmosphere which AtmosphereHandler should be used. You can do the same using atmosphere.xml.
   </td>   
<td></td>
</tr>
<tr>
   <td>org.atmosphere.cpr.AtmosphereHandler.contextRoot 
   </td>   
<td>/   
</td>   
<td>
                  The AtmosphereHandler defined using the property will be mapped to that value. Same as atmosphere.xml
   </td>   
<td></td>
</tr>
<tr>
   <td>org.atmosphere.servlet 
   </td>   
<td>   
</td>   
<td>
                  The Servlet's name to which Atmosphere will dispatch [Meteor](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/cpr/Meteor.html) to
   </td>   
<td></td>
</tr>
<tr>
   <td>org.atmosphere.filter 
   </td>   
<td>   
</td>   
<td>
                  The Filter's name to which Atmosphere will dispatch [Meteor](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/cpr/Meteor.html) to
   </td>   
<td></td>
</tr>
<tr>
   <td>org.atmosphere.mapping 
   </td>   
<td>/*   
</td>   
<td>
                  The Servlet's mapping value to the org.atmosphere.servlet
   </td>   
<td></td>
</tr>
<tr>
   <td>org.atmosphere.filter.name [default is "/*   
</td>   
<td> 
                  The Filter's mapping value to the org.atmosphere.filter
   </td>   
<td></td>
</tr>
<tr>
   <td>org.atmosphere.cpr.BroadcasterCache.strategy 
   </td>   
<td>afterFilter   
</td>   
<td>
                  Define when a broadcasted message is cached. Value can be 'beforeFilter' or 'afterFilter'. Default is afterFilter
   </td>   
<td></td>
</tr>
<tr>
   <td>org.atmosphere.jersey.supportLocationHeader 
   </td>   
<td>false   
</td>   
<td>
                  Support the Jersey location header for resuming. WARNING: this can cause memory leak if the connection is never
   </td>   
<td></td>
</tr>
<tr>
   <td>org.atmosphere.websocket.bannedVersion 
   </td>   
<td>   
</td>   
<td>
                  WebSocket version to exclude and downgrade to comet. Version are separated by comma. Use this property with the [WebSocketHandshakeFilter](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/websocket/WebSocketHandshakeFilter.html)
   </td>   
<td></td>
</tr>
<tr>
   <td>org.atmosphere.container.TomcatCometSupport.discardEOF 
   </td>   
<td>true   
</td>   
<td>
                  Prevent Tomcat from closing connection when inputStream#read() reach the end of the stream, as documented in the tomcat documentation
   </td>   
<td></td>
</tr>
<tr>
   <td>org.atmosphere.websocket.supportBlob 
   </td>   
<td>false   
</td>   
<td>
                  Let Jetty send blob instead of String
   </td>   
<td></td>
</tr>
<tr>
   <td>org.atmosphere.cpr.recycleAtmosphereRequestResponse 
   </td>   
<td>false   
</td>   
<td>
                  Recycle (make them unusable) AtmosphereRequest/Response after wrapping a WebSocket message and delegating it to a Container
   </td>   
<td></td>
</tr>
<tr>
   <td>org.atmosphere.cpr.atmosphereHandlerPath 
   </td>   
<td>/WEB-INF/classes"
                  The location of classes implementing the AtmosphereHandler interface. Default to "/WEB-INF/classes".
   </td>   
<td></td>
</tr>
<tr>
   <td>org.atmosphere.jersey.containerResponseWriterClass 
   </td>   
<td>   
</td>   
<td>
                  Jersey's ContainerResponseWriter.
   </td>   
<td></td>
</tr>
<tr>
   <td>org.atmosphere.websocket.WebSocketProtocol.executeAsync 
   </td>   
<td>true   
</td>   
<td>
                  Execute the [WebSocketProtocol#dispatch](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/websocket/WebSocketProcessor.html#dispatch(org.atmosphere.cpr.AtmosphereRequest)) asynchronously.
   </td>   
<td></td>
</tr>
<tr>
   <td>org.atmosphere.cpr.defaultContextType 
   </td>   
<td>text/plain   
</td>   
<td>
                  The default content-type value used when Atmosphere requires one and none are specified. Default is text/plain.
   </td>   
<td></td>
</tr>
<tr>
   <td>org.atmosphere.cpr.useWrappers 
   </td>   
<td>false   
</td>   
<td>
                  Wrap the AtmosphereRequest/Response within HttpServletRequest/ResponseWrapper.
   </td>   
<td></td>
</tr>
<tr>
   <td>org.atmosphere.cpr.AtmosphereInterceptor 
   </td>   
<td>   
</td>   
<td>
                  A list of [AtmosphereInterceptor](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/cpr/AtmosphereInterceptor.html) to install.
</td></tr></table>