## How to discover supported transport between browsers and server
The following code describes how to discover what the browser and server supports. On the client side:
``` javascript
    var transports = new Array();
    transports[0] = "websocket";
    transports[1] = "sse";
    transports[2] = "jsonp";
    transports[3] = "long-polling";
    transports[4] = "streaming";

    $.each(transports, function (index, transport) {
        var req = new $.atmosphere.AtmosphereRequest();

        req.url = document.location.toString() + "/detect";
        req.contentType = "application/json";
        req.transport = transport;
        req.maxRequest = 0;
        req.fallbackTransport = 'none';
        req.headers = { "negotiating" : "true" };

        req.onOpen = function(response) {
            if (response.transport == transport)) 
                 alert("Supported: " + response.transport);
            req.close;
        }
        $.atmosphere.subscribe(req)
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