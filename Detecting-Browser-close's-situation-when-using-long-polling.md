When the transport is set to long-polling, the AtmosphereResourceEventListener#onDisconnect will be called when:

1. the long-polling connection is resumed.
2. when the browser's window/tab is closed or when the user move to another page.

To differenciate the two scenario and acts accordingly, the following is required

### Client side
On the client side, make sure you enable the Atmosphere's protocol
```js
    var request = { url: document.location.toString() + 'chat',
        transport : 'long-polling' ,
        enableProtocol : true};
   
   request.onClose(response) {
        if (response.state == "unsubscribe") {
            // Tab/window closed
        }
  }
```
On the server side, inside your AtmosphereResourceEventListener#onDisconnect, do:
```java
    @Override
    public void onDisconnect(AtmosphereResourceEvent event) {
        String transport = event.getResource().getRequest().getHeader(HeaderConfig.X_ATMOSPHERE_TRANSPORT);
        if (transport != null && transport.equalsIgnoreCase(HeaderConfig.DISCONNECT)) {
             // Scenario 2: Browser closed the connection
        } else {
             // Scenario 1: Long-Polling Connection resumed.
        }
    }
```
You can also install the [SuspendTrackerInterceptor](https://github.com/Atmosphere/atmosphere/blob/master/modules/cpr/src/main/java/org/atmosphere/interceptor/SuspendTrackerInterceptor.java#L32) for unifying transport behavior.