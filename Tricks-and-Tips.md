## How to discover supported transport between browsers and server
The following code describes how to discover what the browser and server supports. On the client side:
``` javascript
    var transports = new Array();
    transports[0] = "websocket";
    transports[1] = "sse";
    transports[2] = "jsonp";
    transports[3] = "long-polling";
    transports[4] = "streaming";
    transports[5] = "ajax";

    $.each(transports, function (index, transport) {
        var req = new $.atmosphere.AtmosphereRequest();

        req.url = document.location.toString() + 'chat';
        req.contentType = "application/json";
        req.transport = transport;
        req.headers = { "negotiating" : "true" };

        req.onOpen = function(response) {
            detect.append('<p><span style="color:blue">' + transport 
                + ' supported: '  + '</span>' + (response.transport == transport));
        }

        req.onReconnect = function(request) {
            request.close();
        }
        socket.subscribe(req)
    });
```
On the server side, 
```java
public class DetectAtmosphereHandler implements AtmosphereHandler {
    @Override
    public void onRequest(AtmosphereResource r) throws IOException {
        r.getResponse().getWriter().write("OK");    
    }
```
Download the atmosphere-chat to demo live.

## Multiply messages arrives as single response body
If you broadcast multiples messages and the underlying Server buffer them in memory, your atmopshere.js callback or function can be invoked with multiple messages instead of a single message. It may not be an issue if you are using text, but if you are using JSON the parsing may fail because your callback/function gets invoked with multiples JSON messages. To prevent that, just add the following [MessageLengthInterceptor](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/client/MessageLengthInterceptor.html) and your callback will be invoked only with a single message
```xml
        <init-param>
          <param-name>org.atmosphere.cpr.AtmosphereInterceptor</param-name>
          <param-value>org.atmosphere.client.MessageLengthInterceptor</param-value>
        </init-param>
```