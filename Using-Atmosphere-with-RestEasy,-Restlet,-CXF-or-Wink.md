To use Atmosphere with other REST framework, all you need to do is to configure their servlet in atmosphere.xml
```xml
<atmosphere-handlers>
    <!-- CXF -->
    <atmosphere-handler support-session="false"
                        context-root="/*"
                        class-name="org.atmosphere.handler.ReflectorServletProcessor">
        <property name="servletClassName" 
                  value="org.apache.cxf.transport.servlet.CXFServlet"/>
    </atmosphere-handler>
</atmosphere-handlers>

<atmosphere-handlers>
    <!-- RestLet -->
    <atmosphere-handler support-session="false"
                        context-root="/*"
                        class-name="org.atmosphere.handler.ReflectorServletProcessor">
        <property name="servletClassName" 
                  value="org.restlet.ext.servlet.ServerServlet"/>
    </atmosphere-handler>
</atmosphere-handlers>

<atmosphere-handlers>
    <!-- Wink -->
    <atmosphere-handler support-session="false"
                        context-root="/*"
                        class-name="org.atmosphere.handler.ReflectorServletProcessor">
        <property name="servletClassName" 
                  value="org.apache.wink.server.internal.servlet.RestServlet"/>
    </atmosphere-handler>
</atmosphere-handlers>

<atmosphere-handlers>
    <!-- RESTEasy -->
    <atmosphere-handler support-session="false"
                        context-root="/*"
                        class-name="org.atmosphere.handler.ReflectorServletProcessor">
        <property name="servletClassName"  
              value="org.jboss.resteasy.plugins.server.servlet.HttpServletDispatcher"/>
    </atmosphere-handler>
</atmosphere-handlers>
```
And then in your resource you can retrieve the Atmosphere's object by doing:
```java
@Path("/")
public class Foo {
   @Context HttpSrevletRequest req;
   @Path("/suspend")
   public Response suspend() {
          AtmosphereResource r = (AtmosphereResource)
                req.getAttribute("org.atmosphere.cpr.AtmosphereResource");
          r.setBroadcaster(BroadcasterFactory.getDefault().lookup("/myChannel"))
           .suspend();
   }

   @POST
   @Path("/broadcast")
   public String broadcast(String message) {
       BroadcasterFactory.getDefault().get("/myChannel").broadcast(messages);
       return "OK";
   }
}
```