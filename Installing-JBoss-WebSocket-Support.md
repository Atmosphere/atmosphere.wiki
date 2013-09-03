To enable Atmosphere websocket support in JBoss, add the following dependencies to your pom:
```xml
    <dependency>
        <groupId>org.atmosphere</groupId>
        <artifactId>atmosphere-runtime</artifactId>
        <version>1.1.0-SNAPSHOT</version>
    </dependency>
    <dependency>
        <groupId>org.atmosphere.jboss.as</groupId>
        <artifactId>jboss-as-websockets</artifactId>
        <version>0.5</version>
    </dependency>
```
Because jboss-websockets works with AS 7.1.2+ only, you need to build it also like this
```bash
    git clone https://github.com/jbossas/jboss-as.git
    cd jboss-as/
    git checkout 7.1.2.Final
    ./build.sh -DskipTest
```
And finally, APR should be enabled as described by Mike Brock:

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