Opera 12.00 and old WebSocket Protocol implementation has some issues with WebSockets and by default will fallback. If you need to support those with Jetty, you need to add in web.xml:
```xml
               <init-param>
                       <param-name>org.atmosphere.websocket.jetty.minVersion</param-name>
                       <param-value>-1</param-value>
               </init-param>
``` 
and client side set:
```js
    var request = { url: document.location.toString() + 'chat',
        trackMessageLength : true,
        attachHeadersAsQueryString : false,
        enableProtocol : false,
    };
```
to make it work without the Atmosphere's protocol enabled.