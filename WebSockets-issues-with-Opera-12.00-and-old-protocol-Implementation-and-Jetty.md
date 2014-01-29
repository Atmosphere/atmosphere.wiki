Opera 12.00 and old WebSocket Protocol implementation has some issues with WebSockets and by default will fallback. If you need to support those with Jetty 7/8 (Jetty 9 does NOT support older WebSocket protocol drafts), you need to add in web.xml:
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


If you need the Atmosphere protocol enabled, or if you need CORS support you must also set the following init-param in web.xml:
```xml
 <init-param>
  <param-name>org.atmosphere.cpr.disallowModifyQueryString</param-name>
  <param-value>true</param-value>
 </init-param>
```
Then it's possible to configurate client side like this:
```js
    var request = { url: document.location.toString() + 'chat',
        trackMessageLength : true,
        enableProtocol : true,
    };
```

See [#1403](https://github.com/Atmosphere/atmosphere/issues/1403) for more information about the problem.