To use Atmosphere with other REST framework, all you need to do is to configure their servlet in atmosphere.xml
```xml
<atmosphere-handlers>
    <!-- Jersey -->
    <atmosphere-handler support-session="false"
                        context-root="/*"
                        class-name="org.apache.cxf.transport.servlet.CXFServlet">
        <property name="servletClassName" value="com.sun.jersey.spi.container.servlet.ServletContainer"/>
    </atmosphere-handler>
</atmosphere-handlers>
```
And then in your resource you can retrieve the Atmosphere's object by doing:
```java
@Path("/)
public class Foo {
   @Context HttpSrevletRequest req;
   @Path("/suspend")
   public Response suspend() {
          AtmosphereResource r = (AtmosphereResource)
                req.getAttribute("org.atmosphere.cpr.AtmosphereResource");
          r.setBroadcaster(BroadcasterFactory.getDefault().lookup("/myChannel")).suspend();
   }

   @POST
   @Path("/broadcast")
   public String broadcast(String message) {
       BroadcasterFactory.getDefault().get("/myChannel").broadcast(messages);
   }
}
```
