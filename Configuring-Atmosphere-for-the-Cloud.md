An Atmosphere Application can be deployed on the cloud and/or inside a cluster. All you need to do to is to set the appropriate Broadcaster in web/application.xml. 

### Broadcaster

By default, Atmosphere is using the [DefaultBroadcaster](https://github.com/Atmosphere/atmosphere/wiki/Understanding-Broadcaster), which only broadcast events in memory. Enabling one of the Broadcaster described below allow servers/nodes to communicate events between them, e.g when a broadcast operation occurs in on server, the event will also be distributed to other servers. To enable cluster/cloud broadcast, add the following:
```xml
   <param-name>org.atmosphere.cpr.broadcasterClass</param-name>
   <param-value> --- Broadcaster Name --- </param-value>
```
or add the jar in your classpath and Atmosphere will auto discover it.

The available Broadcasters are:
* [JMSBroadcaster](https://github.com/Atmosphere/atmosphere-extensions/blob/master/jms/modules/src/main/java/org/atmosphere/plugin/jms/JMSBroadcaster.java#L67): allow events to be broadcasted using JMS implementation like ActiveMQ.
* [XMPPBroadcaster](https://github.com/Atmosphere/atmosphere-extensions/blob/master/xmpp/modules/src/main/java/org/atmosphere/plugin/xmpp/XMPPBroadcaster.java#L38): Use the XMPP protocol to broadcast events across multiple server. For example, a GMail account can be used to distribute events (because the GMail chat supports XMPP)
* [HazelcastBroadcaster](https://github.com/Atmosphere/atmosphere-extensions/blob/master/hazelcast/modules/src/main/java/org/atmosphere/plugin/hazelcast/HazelcastBroadcaster.java#L36) : allow events to be broadcasted using the [Hazelcast](http://www.hazelcast.com/) framework. 
* [RedisBroadcaster] (https://github.com/Atmosphere/atmosphere-extensions/blob/master/redis/modules/src/main/java/org/atmosphere/plugin/redis/RedisBroadcaster.java#L36):  allow events to be broadcasted using the [Redis](http://redis.io/) pubsub API.
* [JGroupsBroadcaster](https://github.com/Atmosphere/atmosphere-extensions/blob/master/jgroups/modules/src/main/java/org/atmosphere/plugin/jgroups/JGroupsBroadcaster.java): allow events to be broadcasted using the [JGroups](http://www.jgroups.org/) framework.
* [RMIBroadcaster](https://github.com/Atmosphere/atmosphere-extensions/blob/master/rmi/modules/src/main/java/org/atmosphere/plugin/rmi/RMIBroadcaster.java): alow events to be broadcasted using the RMI protocol. 
* [KafkaBroadcaster](https://github.com/Atmosphere/atmosphere-extensions/blob/master/kafka/modules/src/main/java/org/atmosphere/kafka/KafkaBroadcaster.java) : allow events to be broadcasted via the [Kafka](http://kafka.apache.org/) framework. 

### Cache

[BroadcasterCache](https://github.com/Atmosphere/atmosphere/blob/master/modules/cpr/src/main/java/org/atmosphere/cpr/BroadcasterCache.java) delivers message broadcasted before the client reconnects. Using a BroadcasterCache will guarantee that no message will be lost. The framework comes with its default reference implementation which is [UUIDBroadcasterCache](https://github.com/Atmosphere/atmosphere/blob/master/modules/cpr/src/main/java/org/atmosphere/cache/UUIDBroadcasterCache.java). If atmosphere is clustered, then you need to provide a mechanism that updates the cache when a broadcast is sent from another server.

### Session

[AtmosphereResourceSession](https://github.com/Atmosphere/atmosphere/blob/master/modules/cpr/src/main/java/org/atmosphere/cpr/AtmosphereResourceSession.java) provide a simple way to bind properties to an atmosphere resource (identified with a UUID). The [DefaultAtmosphereResourceSession](https://github.com/Atmosphere/atmosphere/blob/master/modules/cpr/src/main/java/org/atmosphere/cpr/DefaultAtmosphereResourceSession.java) provided by atmosphere is based on a memory map and is not reflected to other JVM running an Atmosphere instance. Make sure you are not using any session in your application, otherwise, you need to implement a replication mechanism.