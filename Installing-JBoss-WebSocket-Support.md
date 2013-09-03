To enable Atmosphere websocket support in JBoss, add the following dependencies to your pom:
```xml
    <dependency>
        <groupId>org.atmosphere</groupId>
        <artifactId>atmosphere-runtime-native</artifactId>
        <version>2.0.0.x</version>
    </dependency>
    <dependency>
        <groupId>org.atmosphere.jboss.as</groupId>
        <artifactId>jboss-as-websockets</artifactId>
        <version>0.5</version>
    </dependency>
```
Finally,  APR should be enabled as described by Mike Brock:

To Configure APR in JBoss AS 7.1.x:

In domain/configuration/domain.xml: Change Line:
```xml
    <subsystem xmlns="urn:jboss:domain:web:1.1" 
        default-virtual-server="default-host" native="false">           
```
to:
```xml
    <subsystem xmlns="urn:jboss:domain:web:1.1"
          default-virtual-server="default-host" native="true">
```
For more information about websockets in JBoss, check out these pages:
* [jboss-websockets](https://github.com/Atmosphere/jboss-websockets)
* [WebsocketSupportInAS7](https://community.jboss.org/wiki/WebsocketSupportInAS7)