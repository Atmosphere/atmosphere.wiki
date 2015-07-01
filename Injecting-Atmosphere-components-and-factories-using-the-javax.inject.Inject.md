Starting with Atmosphere 2.3+, the [Inject](http://docs.oracle.com/javaee/6/api/javax/inject/Inject.html) and [PostConstruct](http://docs.oracle.com/javaee/5/api/javax/annotation/PostConstruct.html) annotation are natively supported. You can inject [AtmosphereConfig](http://atmosphere.github.io/atmosphere/apidocs/org/atmosphere/cpr/AtmosphereConfig.html), [AtmosphereFramework](), [AtmosphereFramework](http://atmosphere.github.io/atmosphere/apidocs/org/atmosphere/cpr/AtmosphereFramework.html), [BroadcasterFactory](http://atmosphere.github.io/atmosphere/apidocs/org/atmosphere/cpr/BroadcasterFactory.html), [AtmosphereResourceFactory](http://atmosphere.github.io/atmosphere/apidocs/org/atmosphere/cpr/AtmosphereResourceFactory.html), [MetaBroadcaster](http://atmosphere.github.io/atmosphere/apidocs/org/atmosphere/cpr/MetaBroadcaster.html) and [AtmosphereResourceSessionFactory](http://atmosphere.github.io/atmosphere/apidocs/org/atmosphere/cpr/AtmosphereResourceSessionFactory.html)
```java
        @Inject
        private AtmosphereConfig config;

        @Inject
        private AtmosphereFramework f;

        @Inject
        private AtmosphereResourceFactory resourceFactory;

        @Inject
        private BroadcasterFactory bFactory;

        @Inject
        private MetaBroadcaster m;

        @Inject
        private AtmosphereResourceSessionFactory sessionFactory;

```
You can also use [CDI(jsr 330), Guice or Spring as well](https://github.com/Atmosphere/atmosphere/wiki/Configuring-Atmosphere's-Classes-Creation-and-Injection).

## Request Scoped Injection (2.3.3+)
### Injecting Broadcaster
You can inject `Broadcaster` by using the [@Named](http://docs.oracle.com/javaee/6/api/javax/inject/Named.html)
```java
    @Inject
    @Named("/chat")
    private Broadcaster broadcaster;
```
## Injecting AtmosphereResource, AtmosphereRequest, AtmosphereResponse and AtmosphereResourceEvent:
As simple as:
```java
    @Inject
    private AtmosphereResource resource;
```
## Injecting your own objects
If you are using 2.3.2+, you can also defines under `META-INF/services/org.atmosphere.inject.Injectable`classes that implements the [Injectable](http://goo.gl/7I2d7r) or [InjectIntrospector]() interface so the [AtmosphereObjectFactory](http://goo.gl/oxsxDZ) can inject those objects into your application. For [example](https://github.com/Atmosphere/atmosphere/blob/master/modules/cpr/src/main/java/org/atmosphere/inject/BroadcasterFactoryInjectable.java#L23-L34), Atmosphere uses this mechanism to allow injection of the [classes listed above](https://github.com/Atmosphere/atmosphere/tree/master/modules/cpr/src/main/java/org/atmosphere/inject).

You can also take a look at the chat sample for a [super simple example](https://github.com/Atmosphere/atmosphere-samples/blob/samples-2.3.x/samples/chat/src/main/java/org/atmosphere/samples/chat/ObjectMapperInjectable.java) of custom injection using the `META-INF/services/org.atmosphere.inject.Injectable` [file](https://github.com/Atmosphere/atmosphere-samples/blob/samples-2.3.x/samples/chat/src/main/resources/META-INF/services/org.atmosphere.inject.Injectable).