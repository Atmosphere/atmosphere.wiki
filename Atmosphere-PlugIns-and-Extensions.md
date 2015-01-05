## External PlugIns
### PrimeFaces
The [PrimeFaces](http://www.primefaces.org/) natively supports the Atmosphere Framework. See it live [Samples](http://www.primefaces.org/showcase-labs/push/index.jsf) for more information.

### Netty Framework
The Netty Framework can runs Atmosphere natively. Check the [NettoSphere](https://github.com/Atmosphere/nettosphere) pages for more information.

### Wicket
The [Apache Wicket](http://wicket.apache.org/) framework supports Atmosphere (Wicket Atmosphere module).

### Vaadin
The [Vaadin](https://vaadin.com/home) Framework supports natively support Atmosphere.

### Grails
The [Grails Framework](http://grails.org/) supports Atmosphere via the [Atmosphere Grails PlugIn](http://grails.org/plugin/atmosphere) and the [Atmosphere Meteor Plugin](http://www.grails.org/plugins/atmosphere-meteor).

### Grails-Event-Push
Another great Grails extension is the [Grails Event Push](https://github.com/smaldini/grails-events-push), which is an client-side events bus based.

### RichFaces
The JSF [RichFaces](http://www.jboss.org/richfaces) supports Atmosphere via the [a4j:push](http://showcase.richfaces.org/richfaces/component-sample.jsf?demo=push) extension

### Scalatra
The [Scalatra](http://www.scalatra.org/) framework supports Atmosphere. See the [Atmosphere guide](http://scalatra.org/2.2/guides/async/atmosphere.html) from the official documentation which showcases Scalatra's support for Atmosphere route binding and server-side events, including sample code.

### Apache Tuscany
The [Apache Tuscany](http://tuscany.apache.org/) framework ships [with a binding](http://search.maven.org/#search%7Cgav%7C1%7Cg%3A%22org.apache.tuscany.sca%22%20AND%20a%3A%22tuscany-binding-comet-runtime%22) for Atmosphere.

### Portal
The [Portal](https://github.com/flowersinthesand/portal-java) framework supports Atmosphere via the [portal-atmosphere](https://github.com/flowersinthesand/portal-java/tree/master/atmosphere) module.

## Atmosphere PlugIns 
### SockJS
The [SockJS Protocol](https://github.com/sockjs/sockjs-client) is supported by Atmosphere and the SockJS Javascript can be used to write async applications.

### SocketIO
The [SocketIO Protocol](http://socket.io/) is supported by Atmosphere and the SocketIO Javascript can be used to write async application. Take a look at the [native](https://github.com/Atmosphere/atmosphere-extensions/blob/master/socketio/samples/native-socketio-chat/src/main/webapp/index.html) and [normal](https://github.com/Atmosphere/atmosphere-extensions/blob/master/socketio/samples/socketio-chat/src/main/webapp/javascript/application.js#L1) demo for a quick start!

### GWT
The atmosphere-gwt plugin add Atmosphere support to GWT. The easiest way to get started with that module is to look at our samples [gwt-samples](https://github.com/Atmosphere/atmosphere-samples/tree/master/extensions-samples/gwt)

### Spring
The atmosphere-spring plugin adds Atmosphere Support to [Spring](http://www.springsource.org/). The easiest way to get started with that module is to look at out samples [browse](https://github.com/Atmosphere/atmosphere-samples/tree/master/extensions-samples/spring) or [download](http://search.maven.org/#search|ga|1|atmosphere%20spring). There are also many other ways (just Google Atmosphere + Spring)

### Guice
The atmosphere-guice plugin allows the use of Google [Guice](http://code.google.com/p/google-guice/) with Atmosphere. The easiest way to get started with that module is to look at our samples [browse](https://github.com/Atmosphere/atmosphere-samples/tree/master/extensions-samples/guice/chat-guice) or [download](http://search.maven.org/#search|ga|1|atmosphere%20guice)

### Redis
The atmosphere-redis plugin allows the use of [Redis](http://redis.io/) to distribute [Atmosphere's Broadcast events](http://jfarcand.wordpress.com/tag/atmosphere-comet-websocket-redis-jqeury-pubsub/) into the cloud. The easiest way to get started with that module is to look at our samples [browse](https://github.com/Atmosphere/atmosphere-samples/tree/master/extensions-samples/redis/pom.xml) or [download](http://search.maven.org/#search|ga|1|atmosphere%20redis)

### Hazelcast
The atmosphere-hazelcast plugin allows the use the [Hazelcast](http://www.hazelcast.com/) In-memory Data Grid to distribute Atmosphere's Broadcast into the cloud. The easiest way to get started with that module is to look at our samples [browse](https://github.com/Atmosphere/atmosphere-samples/tree/master/extensions-samples/hazelcast/pom.xml) or [download](http://search.maven.org/#search|ga|1|atmosphere%20hazelcast) [Modify jQuery PubSub](http://search.maven.org/#search|ga|1|atmosphere%20pubsub)

### JGroups
The atmosphere-jgroups plugin allows the use of [JGroups](http://www.jgroups.org/) toolkit for reliable multicast communication to distribute Atmosphere's Broadcast into the cloud. The easiest way to get started with that module is to look at our samples [browse](https://github.com/Atmosphere/atmosphere-samples/tree/master/extensions-samples/jgroups/pom.xml) or [download](http://search.maven.org/#search|ga|1|atmosphere%20jgroups) [Modify jQuery PubSub](http://search.maven.org/#search|ga|1|atmosphere%20pubsub)

### JMS
The atmosphere-jms plugin allows the use of [JMS](http://en.wikipedia.org/wiki/Java_Message_Service) protocol to distribute Atmosphere's Broadcast into the cloud. The easiest way to get started with that module is to look at our samples [browse](https://github.com/Atmosphere/atmosphere-samples/tree/master/extensions-samples/jms/pom.xml) or [download](http://search.maven.org/#search|gav|1|g%3A%22org.atmosphere%22%20AND%20a%3A%22atmosphere-jms%22) [Modify jQuery PubSub](http://search.maven.org/#search|ga|1|atmosphere%20pubsub)

### RMI
The atmosphere-rmi plugin allows the use of the good old RMI protocol to distribute Atmosphere's Broadcast between JVM instances over the network. The easiest way to get started with that module is to look at our [sample](https://github.com/Atmosphere/atmosphere-samples/tree/master/extensions-samples/rmi).

### XMPP
The atmosphere-xmpp plugin allows the use of the [XMPP](http://en.wikipedia.org/wiki/Java_Message_Service) protocol to distribute Atmosphere's Broadcast into the cloud. The easiest way to get started with that module is to look at our samples [browse](https://github.com/Atmosphere/atmosphere-samples/tree/master/extensions-samples/xmpp/pom.xml) or [download](http://search.maven.org/#search|ga|1|atmosphere%20xmpp) [Modify jQuery PubSub](http://search.maven.org/#search|ga|1|atmosphere%20pubsub)

### JAXRS 2
Th atmosphere-jaxrs2 allows the use of the upcoming JAX RS 2 Sepcification. The work in progress JAX-RS 2.0 specification introduces a new async API (which strangely looks like Atmosphere’s own API ;-) ). Atmosphere supports the new Suspend annotation and the ExecutionContext class. The easiest way to get started with that module is to look at our samples [browse](https://github.com/Atmosphere/atmosphere-samples/blob/master/samples/jersey2-chat/src/main/java/org/atmosphere/samples/chat/jersey/Jersey2Resource.java) or [download](http://search.maven.org/#search|ga|1|atmosphere%20jersey2%20chat) 

### Cometd/Bayeux Protocol
The [Cometd/Bayeux Protocol](http://cometd.org) is supported by Atmosphere. Any existing applications can use the atmosphere-cometd extension to bring portability and WebSockets supports, and get free from having to run on Jetty only. 

### Jetty Early WebSocket Implementation
This module add Atmosphere WebSockets support to early Jetty WebSocket implementation (Jetty version 7.2 and lower). [info](http://groups.google.com/group/atmosphere-framework/browse_thread/thread/72602326d6fe436b) [download](http://search.maven.org/#search|ga|1|atmosphere%20jetty)

### WebLogic 11 and lower Native Support
This module adds Atmosphere supports to WebLogic early version. [info](http://groups.google.com/group/atmosphere-framework/browse_thread/thread/b01bf9acb47a015a) [download](http://search.maven.org/#search|ga|1|atmosphere%20weblogic)