By default, Atmosphere's WebSocket implementation will buffer websocket message of size up to 2 Mb. If your application is planning to send messages of larger size, it is recommended to stream those bytes instead of letting Atmosphere to read them in memory. The first task is to add, in web.xml
```xml
<init-param>
   <param-name>org.atmosphere.websocket.WebSocketProtocol</param-name>
   <param-value>org.atmosphere.websocket.protocol.StreamingHttpProtocol</param-value>
</init-param>
```
Note that this Protocol is only available with Atmosphere 2.1. If you are using a lower version, just write your own Protocol by copying [this class](https://github.com/Atmosphere/atmosphere/blob/master/modules/cpr/src/main/java/org/atmosphere/websocket/protocol/StreamingHttpProtocol.java#L46).

Next, instead of writing a [WebSocketHandler](http://atmosphere.github.io/atmosphere/apidocs/org/atmosphere/websocket/WebSocketHandler.html), write an [WebSocketProtocolStream](http://atmosphere.github.io/atmosphere/apidocs/org/atmosphere/websocket/WebSocketStreamingHandler.html) so you can manipulate the stream directly, without any buffering from Atmosphere.