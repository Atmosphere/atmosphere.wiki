## Multiply messages arrives as single response body or are incomplete
If you broadcast multiples messages and the underlying Server buffer them in memory, your atmopshere.js callback or function can be invoked with multiple messages instead of a single message. It may not be an issue if you are using text, but if you are using JSON the parsing may fail because your callback/function gets invoked with multiples JSON messages. To prevent that, just add the following [TrackMessageSizeInterceptor](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/client/TrackMessageSizeInterceptor.html) and your callback will be invoked only with a single message
```xml
        <init-param>
          <param-name>org.atmosphere.cpr.AtmosphereInterceptor</param-name>
          <param-value>org.atmosphere.client.TrackMessageSizeInterceptor</param-value>
        </init-param>
```
Be careful when using the TrackMessageSizeInterceptor because all the write operations will be manipulated by the interceptor. If you are using the Jersey extension and serve pages using a Resource, it is recommended to use the [TrackMessageLengthFilter](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/client/TrackMessageSizeFilter.html) instead, in which case the manipulation will only happens to the message broadcasted using Broadcaster.broadcast(...):
```xml
        <init-param>
          <param-name>org.atmosphere.cpr.broadcastFilterClasses</param-name>
          <param-value>org.atmosphere.client.TrackMessageSizeFilter</param-value>
        </init-param>
```
Be careful as well when using the TrackMessageSizeInterceptor and Jersey. If you write a chunk larger than the default Jersey's internal buffer, the interceptor will not be able to properly works and will wrongly mark the message as smaller. The solution in that case is to [increase the Jersey's internal buffer](http://jersey.java.net/nonav/apidocs/1.11/jersey/constant-values.html#com.sun.jersey.core.util.ReaderWriter.DEFAULT_BUFFER_SIZE).

On the client side, just set trackMessageLength : true
```javascript
    var request = { url: document.location.toString() + 'chat',
                    contentType : "application/json",
                    logLevel : 'debug',
                    transport : 'sse' ,
                    trackMessageLength : true,
                    fallbackTransport: 'long-polling'};
```