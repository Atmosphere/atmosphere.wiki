## Multiply messages arrives as single response body or are incomplete
If you broadcast multiples messages and the underlying Server buffer them in memory, your atmopshere.js callback or function can be invoked with multiple messages instead of a single message. It may not be an issue if you are using text, but if you are using JSON the parsing may fail because your callback/function gets invoked with multiples JSON messages. To prevent that, just add the following [TrackMessageSizeInterceptor](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/client/TrackMessageSizeInterceptor.html) and your callback will be invoked only with a single message
```xml
        <init-param>
          <param-name>org.atmosphere.cpr.AtmosphereInterceptor</param-name>
          <param-value>org.atmosphere.client.TrackMessageSizeInterceptor</param-value>
        </init-param>
```
On the client side, just set trackMessageLength : true
```javascript
    var request = { url: document.location.toString() + 'chat',
                    contentType : "application/json",
                    logLevel : 'debug',
                    transport : 'sse' ,
                    trackMessageLength : true,
                    fallbackTransport: 'long-polling'};
```