The framework ships with several implementation of [AtmosphereInterceptor](https://github.com/Atmosphere/atmosphere/wiki/Using-AtmosphereInterceptor-to-customize-Atmosphere-Framework-Dispatch-Mechanism). Interceptors are called before and after AtmosphereHandler. You can define AtmosphereInterceptors that apply to all AtmosphereHandlers by annotating them using:
```java
 @AtmosphereInterceptorService
```
or per Meteor or AtmosphereHandler using
```java
 @MeteorService(interceptors={...})

 @AtmosphereHandlerService(interceptors={...})  
```
You can also define them in web.xml/atmosphere.xml
```xml
   // web.xml
   <init-param>
      <param-name>org.atmosphere.cpr.AtmosphereInterceptor</param-name>
      <param-value>list of classes</param-value>
   </init-param>

   // application.xml
   <applicationConfig>
      <param-name>org.atmosphere.cpr.AtmosphereInterceptor</param-name>
      <param-value>list of classes</param-value>
   </applicationConfig>
```
or per AtmosphereHandler in atmosphere.xml
```xml
<atmosphere-handler 
    support-session="true"
    context-root="/*" class-name="..."
    broadcaster="..."
    broadcasterCache=""
    broadcastFilterClasses=""
    interceptorClasses=""
    comet-support=""
>
```

AtmosphereInterceptor allows an application to customize the request/response before they get delivered to the AtmosphereHandler. Atmosphere ships with several implementation:
* [SSEAtmosphereInterceptor](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/interceptor/SSEAtmosphereInterceptor.html): Add supports for HTML5 Server Side Events. Installed by default.
* [CometdAtmosphereInterceptor](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/cometd/CometdAtmosphereInterceptor.html): The support for the [Cometd](http://cometd.org) framework.
* [JSONPAtmosphereInterceptor](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/interceptor/JSONPAtmosphereInterceptor.html): Add supports for JSONP/Callback transport. Installed by default.
* [AtmosphereResourceLifecycleInterceptor](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/interceptor/AtmosphereResourceLifecycleInterceptor.html): Manage the life cycle of an AtmosphereResource. By default, the interceptor always suspends GET requests, and automatically resumes/flushes/handles the response's state.
* [MessageLengthInterceptor](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/client/MessageLengthInterceptor.html): An interceptor that adds a special String "|" at the end of a broadcasted message, allowing the atmosphere.js javascript client to detect if one or several messages where aggregated in one write operations and delivered as a single message. 
* [BroadcastOnPostAtmosphereInterceptor](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/interceptor/BroadcastOnPostAtmosphereInterceptor.html): An interceptor that broadcasts the request's body after it has been delivered to an AtmosphereHandler.

### Reducing the lines of code in your application
Without interceptor, an AtmosphereHandler would look like
```java
@AtmosphereHandlerService(path="/chat")
public class ChatAtmosphereHandler implements AtmosphereHandler {

    @Override
    public void onRequest(AtmosphereResource r) 
           throws IOException {

        AtmosphereRequest req = r.getRequest();
        // First, tell Atmosphere
        // to allow bi-directional communication by suspending.
        if (req.getMethod().equalsIgnoreCase("GET")) {
                r.suspend();
        // Second, broadcast message to all connected users.
        } else if (req.getMethod().equalsIgnoreCase("POST")) {
            r.getBroadcaster().broadcast(req.getReader().readLine().trim());
        }
    }

    @Override
    public void onStateChange(AtmosphereResourceEvent event) 
            throws IOException {
        AtmosphereResource r = event.getResource();
        AtmosphereResponse res = r.getResponse();

        if (event.isSuspended()) {
            ...

            switch (r.transport()) {
                case JSONP:
                case AJAX:
                case LONG_POLLING:
                    event.getResource().resume();
                    break;
                default:
                    res.getWriter().flush();
                    break;
            }
        } 
    }
```
Now let the framework manage the AtmosphereResource:
```java
@AtmosphereHandlerService(path = "/chat", interceptors=
{AtmosphereResourceLifecycleInterceptor.class})
public class SocketIOChatAtmosphereHandler implements AtmosphereHandler {

    @Override
    public void onRequest(AtmosphereResource r) 
           throws IOException {
        r.getBroadcaster().broadcast(r.getRequest().getReader().readLine());
    }

    @Override
    public void onStateChange(AtmosphereResourceEvent event) 
           throws IOException {
        AtmosphereResource r = event.getResource();
        AtmosphereResponse res = r.getResponse();

        if (event.isSuspended()) {
            .....
        }
    }
```
Better, if you don't want to handle the broadcast operation as well, just do:
```java
@AtmosphereHandlerService(path = "/chat", interceptors= 
{AtmosphereResourceLifecycleInterceptor.class,
 BroadcastOnPostAtmosphereInterceptor.class})
public class SocketIOChatAtmosphereHandler implements AtmosphereHandler {

    @Override
    public void onRequest(AtmosphereResource r) 
       throws IOException {
    }

    @Override
    public void onStateChange(AtmosphereResourceEvent event) 
           throws IOException {
        AtmosphereResource r = event.getResource();
        AtmosphereResponse res = r.getResponse();

        if (event.isSuspended()) {
            .....
        }
    }
```