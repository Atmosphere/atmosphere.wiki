If you are using Atmosphere 1.0.x and one of the [BroadcasterCache](https://github.com/Atmosphere/atmosphere/wiki/Understanding-BroadcasterCache) and a BroadcastFilter like [TrackMessageSizeFilter](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/client/TrackMessageSizeFilter.html), you need to make sure the cached messages isn't the transformed one, e.g the message that was manipulated by the TrackMessageSizeFilter by adding
```xml
<init-param>
   <param-name>org.atmosphere.cpr.BroadcasterCache.strategy</param-name>
   <param-value>beforeFilter</param-value>
</init-param>
``` 