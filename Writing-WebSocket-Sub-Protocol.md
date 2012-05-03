The Atmosphere Framework easily allow the implementation of custom WebSocket Protocol (or sub protocol). Implementation of  [WebSocketProtocol](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/websocket/WebSocketProcessor.html) as portable and works transparently on [server](https://github.com/Atmosphere/atmosphere/wiki/Supported-WebServers-and-Browsers) supporting the WebSocket. The interface to implement is called WebSocketProtocol. You define it in web.xml or application.xml
In web.xml
```xml
        <init-param>
            <param-name>org.atmosphere.websocket.WebSocketProtocol</param-name>
            <param-value>org.foo.BarWebSocketProtocol</param-value>
        </init-param>
```
or in atmosphere.xml
```xml
        <applicationConfig>
            <param-name>org.atmosphere.cpr.AtmosphereInterceptor</param-name>
            <param-value>org.foo.BarrWebSocketProtocol</param-value>
        </applicationConfig>
```
The API is defined as
```java
    /**
     * Allow an implementation to query the AtmosphereConfig of init-param, etc.
     *
     * @param config {@link org.atmosphere.cpr.AtmosphereConfig}
     */
    void configure(AtmosphereConfig config);

    /**
     * Parse the WebSocket message, and delegate the processing to the AtmosphereFramework#asyncSupport or
     * to any existing technology. Invoking  AtmosphereFramework#asyncSupport will delegate the request processing
     * to the targetted AtmosphereHandler implementation. Returning null means this implementation will
     * handle itself the processing/dispatching of the WebSocket's request;
     * <br>
     * As an example, this is how Websocket messages are delegated to the
     * Jersey runtime.
     * <br>
     *
     * @param webSocket The {@link WebSocket} connection
     * @param data      The Websocket message
     */
    List<AtmosphereRequest> onMessage(WebSocket webSocket, String data);

    /**
     * Parse the WebSocket message, and delegate the processing to the AtmosphereFramework#asyncSupport or
     * to any existing technology. Invoking  AtmosphereFramework#asyncSupport will delegate the request processing
     * to the targetted AtmosphereHandler implementation. Returning null means this implementation will
     * handle itself the processing/dispatching of the WebSocket's request;
     * <br>
     * As an example, this is how Websocket messages are delegated to the Jersey runtime.
     * <br>
     *
     * @param webSocket The {@link WebSocket} connection
     * @param offset    offset message index
     * @param length    length of the message.
     */
    List<AtmosphereRequest> onMessage(WebSocket webSocket, byte[] data, int offset, int length);

    /**
     * Invoked when a WebSocket is opened
     * @param webSocket {@link WebSocket}
     */
    void onOpen(WebSocket webSocket);

    /**
     * Invoked when a WebSocket is closed
     * @param webSocket {@link WebSocket}
     */
    void onClose(WebSocket webSocket);

    /**
     * Invoked when an error occurs.
     * @param webSocket {@link WebSocket}
     * @param t a WebSocketException
     */
    void onError(WebSocket webSocket, WebSocketProcessor.WebSocketException t);
```
The Atmosphere Framework will invoke the API in the following order:
1. configure : when the framework starts, you can customize your implementation of WebSocketProtcol. 
2. onOpen : When a WebSocket is opened. You can manipulate the associated [AtmosphereResource]() at that time, by suspending the response, adding special headers, etc. It is recommended to not manipulate the AtmosphereResource's request/response in that method and instead write an [AtmosphereInterceptor]() instead.
3. onMessage : invoked when bytes or text messages are received. This is where you manipulate the message. You can digest the message or create a list of AtmosphereResource based on the message's content.  