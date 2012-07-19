Sometimes it is needed to inject Atmosphere's Component inside a Jersey Resource. The following components can be injected by using the [@Context](http://jersey.java.net/nonav/documentation/latest/user-guide.html#d4e516), [@PathParam](http://jersey.java.net/nonav/documentation/latest/user-guide.html#d4e247) @QueryParam, @MatrixParam, @HeaderParam, @CookieParam, @FormParam etc. annotation
* AtmosphereResource
* Broadcaster
* BroadcasterFactory

For example
**@Context**
```java
  @Context AtmosphereResource resource
```
**@PathParam**
```java
  public String inject(@PathParam("test") Broadcaster broadcaster) {
     ...
  }
```