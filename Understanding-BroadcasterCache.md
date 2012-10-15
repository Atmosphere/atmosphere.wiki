The [BroadcasterCache](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/cpr/BroadcasterCache.html) is an API that allows the caching of [Broadcaster](https://github.com/Atmosphere/atmosphere/wiki/Understanding-Broadcaster) messages. Caching is required, if you don't want to lose broadcasted messages. You can lose messages under the following scenario:

1. When a connection gets closed (by a proxy, a timeout, the browser, the server), the Broadcaster.broadcast operation might still be in the process of delivering a message to that connection. Since that connection is closed, the message will be lost.
2. Similar to 1, when a Browser reconnects, during the reconnection process messages can always be broadcasted and may not be delivered to that connection properly.

By default, the Atmosphere Framework doesn't install a BroadcasterCache, but ships with two implementations:

* [HeaderBroadcasterCache](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/cache/HeaderBroadcasterCache.html): This implementation is using a special header **X-Cache-Date : time** shared between the browser and the server. The header is added every time the server writes a response. If the connection drops or the browser reconnects, it sends back that header to tell the server when, in milliseconds, the last message was received.
* [SessionBroadcasterCache](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/cache/SessionBroadcasterCache.html) : Similar to HeaderBroadcasterCache, but this time the timestamp is cached inside the HttpSession using the **org.atmosphere.cpr.BroadcasterCache** attribute to store the timestamp of the last message that was sent to the browser.

You can also easily write your own BroadcasterCache. As an example, the Atmosphere's sample for the [jquery-socket](https://github.com/flowersinthesand/jquery-socket) library has a pretty simple custom [implementation](https://github.com/flowersinthesand/jquery-socket/blob/master/samples/atmosphere-ws-stream-longpoll/src/main/java/org/flowersinthesand/chat/EventIdBroadcasterCache.java#L7).

To install a BroadcasterCache, just add, in web.xml or application.xml:
```xml
        <init-param>
            <param-name>org.atmosphere.cpr.broadcasterCacheClass</param-name>
            <param-value>org....</param-value>
        </init-param>
```
You can also annotate your implementation by using the @BroadcasterCacheService as:
```java
  @BroadcasterCacheService
  public class MyBroadcasterCache implements BroadcasterCache {...}
```
You can also configure them at runtime, per Broadcaster, by doing
```java
   Broadcaster.getBroadcasterConfig().setBroadcasterCache(new MyBroadcasterCache());
```
When used with BroadcastFilter, you can control which of the original or the filtered message gets cached by using
```xml
      <init-param>
            <param-name>org.atmosphere.cpr.BroadcasterCache.strategy</param-name>
            <param-value>beforeFilter|afterFilter</param-value>
       </init-param>
```
**Finally**, if you are using BroadcasterCache without extending the [AbstractReflectorAtmosphereHandler](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/handler/AbstractReflectorAtmosphereHandler.html), your AtmosphereHandler.onStateChange will be invoked with an AtmosphereResourceEvent which will return:
```java
   List<Object> cachedMessage = (List<Object>) atmosphereResourceEvent.getMessage(); 
```
It is recommended to extend AbstractReflectorAtmosphereHandler or make sure the above case is well handled.

### Filtering Cached Messages
You can filter the messages that get cached inside a BroadcasterCache by adding one or more [BroadcasterCacheInspector], which is a simple interface defined as:
```java
public interface BroadcasterCacheInspector {
    /**
     * Inspect the {@link BroadcasterCache.Message} and return true if the message can be cached, false if not. A
     * Message can also be modified
     * @param message {@link BroadcasterCache.Message}
     * @return true if allowed to be cached, false if not.
     */
    boolean inspect(BroadcasterCache.Message message);
}
```
Return true means the message will be cached. You can also modify the message inside the inspect method.

You can programmatically add inspectors by doing:
```java
   myBroadcaster.getBroadcasterCache().inspector(new BroadcasterCacheInspector() {
            @Override
            public boolean inspect(BroadcasterCache.Message message) {
                // Allow all messages to be cached
                return true;
            }
        });
```
or use the @BroadcasterCacheInspectorService annotation
```java
@BroadcasterCacheInspector
public class MyInspector implements BroadcasterCacheInspector {
       @Override
       public boolean inspect(BroadcasterCache.Message message) {
           // Allow all messages to be cached
           return true;
       }
}
```