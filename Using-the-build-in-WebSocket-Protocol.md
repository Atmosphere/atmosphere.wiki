When using WebSockets, you can enable a really simple WebSocket Sub-Protocol to pass, along with a WebSocket messages, some URI which are used by Atmosphere to dispatch to the appropriate resource. The first steps is to enable the sub-protocol on the [SimpleHttpProtocol](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/websocket/protocol/SimpleHttpProtocol.html):
```xml
    <init-param>
      <param-name>org.atmosphere.websocket.pathDelimiter</param-name>
      <param-value>@@</param-value>
    </init-param>
```
The path can be any character and that will be used to find the websocket message. On the client side, you enable it by doing:
```javascript
    var request = { url: document.location.toString() + 'chat',
                    webSocketUrl : '/a URI relative to the url value',
                    webSocketPathDelimiter : "@@" }
};
```
For example, 
```javascript
    var request = { url: document.location.toString() + 'chat',
                    webSocketUrl : '/room1',
                    webSocketPathDelimiter : "@@" }
```
Doing:
```javascript
   var subSock = $.atmosphere.subscribe(request);
   subSock.push("hello room1");
```
will match the @Post method of:
```java

@Path("/chat")
 public class ResourceChat {

    @Suspend(contentType = "application/json")
    @GET
    public String suspend() {
       return "";
    }

     @Broadcast(writeEntity = false)
     @POST
     @Path("/room1")
     @Produces("application/json")
     public Response broadcast(Message message) {
          return new Response(message.author, message.message);
     }
 }
```
