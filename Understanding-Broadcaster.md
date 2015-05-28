### Understanding Broadcaster
A [Broadcaster](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/cpr/Broadcaster.html) implements the publish/subscribe paradigm. An application can subscribe to one or many Broadcasters to get notified about events.  By default, a single Broadcaster is created by the framework and associated with every new [AtmosphereResource](https://github.com/Atmosphere/atmosphere/wiki/Understanding-AtmosphereResource). The default Broadcaster's id is always "/*", which means that if you invoke
```java
 Future<Object> f = broadcaster.broadcast("hello");
```
all AtmosphereResource objects associated with the broadcaster will get notified and will have a chance to handle the event. By default, broadcaster.broadcast("hello") is an asynchronous operation and won't block. If you want to get notified when the asynchronous execution complete, you can either use the returned Future
```java
  Future<Object> f = broadcaster.broadcast("hello");
  f.get(); // blocking until broadcast completed.
```
or you can add a [BroadcasterListener](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/cpr/BroadcasterListener.html) that will be invoked when the broadcast operation completes.
```java
broadcaster.addBroadcasterListener(new BroadcasterListener() {
   public void onComplete(Broadcaster b) {
       // do something
   }
}.broadcast("hello");
```
You can associate a Broadcaster with an AtmosphereResource by doing
```java
  atmosphereResource.setBroadcaster(broadcaster);

  ...

  // Always return the broadcaster at position 0, or the one used when calling setBroadcaster(...);
  Broadcaster b = atmosphereResource.getBroadcaster();
```
or
```java
  atmosphereResource.addBroadcaster(broadcaster);

  ...

  // Return all Broadcasters
  List<Broadcaster> l = atmosphereResource.broadcasters();
```
You can associate an AtmosphereResource to several Broadcasters by doing
```java
 broadcaster.addAtmosphereResource(atmosphereResource);
```
As an example, implementing a Twitter like application using the Atmosphere Framework would consist of creating one Broadcaster per Twitter account (check [this page](Getting-BroadcasterFactory-and-AtmosphereResourceFactory-with-2.2-and-newer) for information on how to retrieve a BroadcasterFactory instance):
```java
 Broadcaster b = broadcasterFactory.get("jfarcand");
 Broadcaster b2 = broadcasterFactory.get("atmo_framework");
```
If user 'jfarcand" wants to be notified when 'atmo_framework' publish a tweet, you just associate the AtmosphereResource representing 'jfarcand' to the 'atmo_framework' Broadcaster:
```java
  b2.addAtmosphereResource(atmosphereResource);
```
You can create channels (or Broadcasters) on the fly, using the [BroadcasterFactory](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/cpr/BroadcasterFactory.html) class.

### MetaBroadcaster
The [MetaBroadcaster](http://atmosphere.github.com/atmosphere/apidocs/index.html?org/atmosphere/cpr/MetaBroadcaster.html) utility class can be really helpful when you want to broadcast messages to all or a subset of existing Broadcasters. For example, executing

```java
metaBroadcaster.broadcastTo("/", "hello world");
```

will broadcast the "hello world" message to all AtmosphereResource associated to all Broadcaster. To be more specific, assume you create
```java
  broadcasterFactory.get("/a");
  broadcasterFactory.get("/a/a1");
  broadcasterFactory.get("/a/a2");
  broadcasterFactory.get("/b");
  broadcasterFactory.get("/c");
```
Doing
```java
   metaBroadcaster.broadcastTo("/a/*", "hello world");
```
is equivalent of doing:
```java
  // Retrieve the Broadcaster named "/a/a1"
  broadcasterFactory.lookup("/a/a1", true).broadcast("hello world");
  // Retrieve the Broadcaster named "/a/a2"
  broadcasterFactory).lookup("/a/a2", true).broadcast("hello world");
```
You can also schedule periodic tasks using the 
```java
   metaBroadcaster.scheduleTo("/a/*", new Callable<String>() {
         public String call() {
             return "Hello world";   
         }
   }, 10, TimeUnit.SECONDS);
```
is equivalent of doing:
```java
  // Retrieve the Broadcaster named "/a/a1"
  broadcasterFactory.lookup("/a/a1", true).scheduleFixedBroadcast(new Callable<String>() {
         public String call() {
             return "Hello world";   
         }
   }, 10, TimeUnit.SECONDS)
  // Retrieve the Broadcaster named "/a/a2"
  broadcasterFactory.lookup("/a/a2", true).scheduleFixedBroadcast(new Callable<String>() {
         public String call() {
             return "Hello world";   
         }
   }, 10, TimeUnit.SECONDS)
```
By default there is no cache associated with a MetaBroadcaster. That means broadcasted messages can be lost if you do
```java
  metaBroadcaster.broadcastTo("/a/*", "hello world");
```
when there are no associated AtmosphereResource found. You can configure a [MetaBroadcasterCache](http://atmosphere.github.io/atmosphere/apidocs/org/atmosphere/cpr/MetaBroadcaster.MetaBroadcasterCache.html) by doing:
```java
  metaBroadcaster.cache(new MetaBroadcaster.ThirtySecondsCache(m, framework.getAtmosphereConfig()));
```

Finally, MetaBroadcaster also supports BroadcastListener
```java
metaBroadcaster.addBroadcasterListener(new BroadcasterListener() {
   public void onComplete(Broadcaster b) {
       // do something
   }
}.broadcastTo("/*", hello");
```
### BroadcasterConfig
A unique instance of [BroadcasterConfig](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/cpr/BroadcasterConfig.html) is always associated with a Broadcaster. You can use a BroadcasterConfig to set ExecutorServices, add [BroadcastFilter](https://github.com/Atmosphere/atmosphere/wiki/Understanding-BroadcastFilter) and set a [BroadcasterCache](https://github.com/Atmosphere/atmosphere/wiki/Understanding-BroadcasterCache). 

### Configuring the default [Broadcaster](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/cpr/Broadcaster.html)
By default, Atmosphere is using the [DefaultBroadcaster](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/cpr/DefaultBroadcaster.html) and [JerseyBroadcaster](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/jersey/JerseyBroadcaster.html) if atmosphere-jersey is used. You can either extend those Broadcasters or write your own. You can configure it by doing:
In web.xml
```xml
        <init-param>
            <param-name>org.atmosphere.cpr.broadcasterClass</param-name>
            <param-value>org....</param-value>
        </init-param>
```
or in atmosphere.xml
```xml
        <applicationConfig>
            <param-name>org.atmosphere.cpr.broadcasterClass</param-name>
            <param-value>org...</param-value>
        </applicationConfig>
```
You can also annotate your Broadcaster implementation by using the BroadcasterService annotation:
```java
   @BroadcasterService
   public class MyBroadcaster implements Broadcaster {...}
```
### Atmosphere auto discovery of Broadcaster
Atmosphere is able to auto discover the following Broadcaster when available on the classpath
* [RedisBroadcaster](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/plugin/redis/RedisBroadcaster.html)
* [JGroupsBroadcaster](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/plugin/jgroups/JGroupsBroadcaster.html)
* [XMPPBroadcaster](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/plugin/xmpp/XMPPBroadcaster.html)
* [HazelcastBroadcaster](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/plugin/hazelcast/HazelcastBroadcaster.html)
* [JMSBroadcaster](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/plugin/jms/JMSBroadcaster.html)
* [KafkaBroadcaster](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/kafka/KafkaBroadcaster.html)

That means you don't have to specify them by default.
### Asynchronous I/O and Broadcast
By default, a Broadcaster always creates three ExecutorServices: one for supporting asynchronous broadcast, one for supporting asynchronous write and one for scheduling tasks. If you don't need asynchronous I/O, it is recommended you use the [SimpleBroadcaster](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/util/SimpleBroadcaster.html) or [SimpleJerseyBroadcaster](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/jersey/util/JerseySimpleBroadcaster.html), they aren't using any ExecutorServices.

### Preventing Out Of Memory
#### Using shareable ExecutorServices
If your application creates a lot of Broadcasters, you may experience some **Out Of Memory** error because too many instances of ExecutorServices have been created, e.g number of broadcaster * 3. If that's the case, you can configure Atmosphere to share ExecutorServices amongst Broadcasters. In that case only two ExecutorServices will be created:
##### Programatically
```java
 Broadcaster b = broadcasterFactory.get();
 b.getBroacasterConfig().setExecutorServices(...).setAsyncWriteService(...);
```
##### Using web/atmosphere.xml
In web.xml
```xml
        <init-param>
            <param-name>org.atmosphere.cpr.broadcaster.shareableThreadPool</param-name>
            <param-value>true</param-value>
        </init-param>
```
or in atmosphere.xml
```xml
        <applicationConfig>
            <param-name>org.atmosphere.cpr.broadcaster.shareableThreadPool</param-name>
            <param-value>true</param-value>
        </applicationConfig>
```
#### Configuring the maximum threads used by a Broadcaster.
To configure the maximum threads created by the Broadcaster of the message delivery, just add
```xml
        <init-param>
            <param-name>org.atmosphere.cpr.broadcaster.maxProcessingThreads</param-name>
            <param-value>10</param-value>
        </init-param>
```
and for the one used for the write operation,
```xml
        <init-param>
            <param-name>org.atmosphere.cpr.broadcaster.maxAsyncWriteThreads</param-name>
            <param-value>10</param-value>
        </init-param>
```

#### Using BroadcasterFilter
Instead of creating several Broadcasters, you can always reduce the number by instead adding [BroadcasterFilter](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/cpr/BroadcastFilter.html) and [PerRequestBroadcasterFilter](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/cpr/PerRequestBroadcastFilter.html) to a Broadcaster. You can then filter which broadcasted messages get delivered to which AtmosphereResource (client).
```java
 Broadcaster b = broadcasterFactory.get();
 b.getBroacasterConfig().addFilter(...);
```

#### Using BroadcasterLifeCyclePolicy
Another way to prevent or reduce memory usage is by configuring a [BroadcasterFactoryLifecyclePolicy](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/cpr/BroadcasterLifeCyclePolicy.ATMOSPHERE_RESOURCE_POLICY.html). Supported policies are:
* IDLE: Release all resources associated with the Broadcaster when the idle time expires. Suspended AtmosphereResource will NOT get resumed and instead be closed right away.
* IDLE_DESTROY: Release all resources associated with the Broadcaster when the idle time expires and destroy the Broadcaster. This operation removes the Broadcaster from it's associated BroadcasterFactory. Suspended AtmosphereResource will NOT get resumed and instead be closed right away.
* IDLE_RESUME: Release all resources associated with the Broadcaster when the idle time expires. All associated AtmosphereResource WILL BE resumed and the Broadcaster will be destroyed.
* EMPTY: If there is no AtmosphereResource associated with the Broadcaster, release all resources.
* EMPTY_DESTROY: If there is no AtmosphereResource associated with the Broadcaster, release all resources and destroy the Broadcaster. This operation removes the Broadcaster from it's associated BroadcasterFactory
* NEVER: Never release or destroy the Broadcaster from it's associated BroadcasterFactory

The default is NEVER, which means that a fair amount of Broadcasters may 'polute' the BroadcasterFactory if not handled properly. BroadcasterFactoryLifecyclePolicy can be configured
##### Programmatically
You can configure the policy on a Broadcaster directly:
```java
 Broadcaster b = broadcasterFactory.get();
 b.setBroadcasterLifeCyclePolicy(BroadcasterLifeCyclePolicy.IDLE);
```
You can also associate [BroadcasterLifeCyclePolicyListener](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/cpr/BroadcasterLifeCyclePolicyListener.html) to a Broadcaster so you get notified when a policy is executed.
```java
 b.addBroadcasterLifeCyclePolicyListener(new BroadcasterLifeCyclePolicyListener() {...});
```
so instead of creating a new one, the "destroyed" one will be marked as "alive" and can be re-used.
##### Using web/atmosphere.xml
In web.xml
```xml
        <init-param>
            <param-name>org.atmosphere.cpr.broadcasterLifeCyclePolicy</param-name>
            <param-value>IDLE</param-value>
        </init-param>
```
or in atmosphere.xml
```xml
        <applicationConfig>
            <param-name>org.atmosphere.cpr.broadcasterLifeCyclePolicy</param-name>
            <param-value>IDLE</param-value>
        </applicationConfig>
```
**NOTE: If you set the policy to xxx_DESTROY, the associated BroadcasterCache will also be destroyed, and your application may start LOOSING messages between the time the Broacascaster with the same name is getting recreated.** 
#### Recovering a destroyed Broadcaster
A Broadcaster may have been destroyed but still available from the BroadcasterFactory. To re-use destroyed broadcaster, you can add, in web/application.xml
```xml
        <init-param>
            <param-name>org.atmosphere.cpr.recoverFromDestroyedBroadcaster</param-name>
            <param-value>true</param-value>
        </init-param>
```