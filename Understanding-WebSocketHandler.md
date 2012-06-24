<font color="green">If you are planning to write pure WebSocket application, the [WebSocketHandler]() API is for you. If your application will use other transport like long-polling and http-streaming, or if you want to delegate WebSocket messages to your [AtmosphereHandler](), take a look at the [WebSocketProtocol](https://github.com/Atmosphere/atmosphere/wiki/Writing-WebSocket-Sub-Protocol) documentation.</font>

## WebSocketHandler
A WebSocketHandler is simple implementation of a WebSocketProtocol. The abstract class is defined as:
```java
public abstract class WebSocketHandler implements WebSocketProtocol {

    /**
     * Invoked when a byte message is received.
     *
     * @param webSocket a WebSocket
     * @param data
     * @param offset
     * @param length
     */
    public void onByteMessage(WebSocket webSocket, byte[] data, int offset, int length) {
    }

    /**
     * Invoked when a String message is received
     *
     * @param webSocket a {@link WebSocket}
     * @param data
     */
    public void onTextMessage(WebSocket webSocket, String data) {
    }

    @Override
    public final void configure(AtmosphereConfig config) {
    }

    @Override
    public void onOpen(WebSocket webSocket) {
        webSocket.resource().suspend(-1);
    }

    @Override
    public void onClose(WebSocket webSocket) {
        webSocket.resource().resume();
    }

    @Override
    public void onError(WebSocket webSocket, WebSocketProcessor.WebSocketException t) {
    }
```
All you need to do is to extends the appropriate API. Most of the time an application will just have to implement the onOpen and onText|ByteMessage, like:
```java
    @Override
    public void onTextMessage(WebSocket webSocket, String message) {
        AtmosphereResource r = webSocket.resource();
        Broadcaster b = lookupBroadcaster(r.getRequest().getPathInfo());

        if (message != null && message.indexOf("message") != -1) {
            b.broadcast(message.substring("message=".length()));
        }
    }

    @Override
    public void onOpen(WebSocket webSocket) {
        // Accept the handshake by suspending the response.
        AtmosphereResource r = webSocket.resource();
        // Create a Broadcaster based on the path
        Broadcaster b = lookupBroadcaster(r.getRequest().getPathInfo());
        r.setBroadcaster(b);
        r.addEventListener(new WebSocketEventListenerAdapter());
        r.suspend(-1);
    }
```