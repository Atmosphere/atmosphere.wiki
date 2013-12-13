The current Safari version (~5.1.5 ... on OS X and iOS) implements an old version of the <a href="http://tools.ietf.org/html/rfc6455">WebSockets specifications</a>. This old version can  cause major issues with Java WebServer  in production. Here is some recommendations to workaround Safari. 

First, let's take a look at Atmospehre's supported WebSockets Server
<table width="100%">
<tbody>
<tr>
<td><strong>WebServers</strong></td>
<td><strong>Version</strong></td>
<td><strong>Specification</strong></td>
<td><strong>Safari Stability</strong></td>
</tr>
<tr>
<td>Tomcat</td>
<td>7.0.27 and up</td>
<td>hybi-13 and up</td>
<td><span style="color:#ff0000;">NOT SUPPORTED</span></td>
</tr>
<tr>
<td>Jetty</td>
<td>7.0 to 7.4.5</td>
<td>Up to hybi-12</td>
<td>UNSTABLE: Server suffer High CPU when Safari's WebSocket connection get closed.</td>
</tr>
<tr>
<td>Jetty</td>
<td>7.5.x to 7.6.2</td>
<td>Up to hybi-12</td>
<td>UNSTABLE: Server suffer High CPU when Safari's WebSocket connection get closed.</td>
</tr>
<tr>
<td>Jetty</td>
<td>7.5.x to 7.6.2</td>
<td>Up to hybi-13</td>
<td>UNSTABLE: Server suffer High CPU when Safari's WebSocket connection get closed.</td>
</tr>
<tr>
<td>Jetty</td>
<td>8.x to 8.1.2</td>
<td>Up to hybi-13</td>
<td>UNSTABLE: Server suffer High CPU when Safari's WebSocket connection get closed.</td>
</tr>
<tr>
<td>Jetty</td>
<td>7.6.3</td>
<td>All hybi version</td>
<td><span style="color:#993300;">STABLE</span></td>
</tr>
<tr>
<td>Jetty</td>
<td>8.1.3</td>
<td>All hybi version</td>
<td><span style="color:#993300;">STABLE</span></td>
</tr>
<tr>
<td>GlassFish</td>
<td>3.1.1</td>
<td>All hybi version</td>
<td>UNSTABLE: Suffer many API bugs</td>
</tr>
<tr>
<td>GlassFish</td>
<td>3.1.2</td>
<td>All hybi version</td>
<td><span style="color:#993300;">STABLE</span></td>
</tr>
<tr>
<td>NettoSphere (based on Netty Framework)</td>
<td>1.x</td>
<td>All hybi version</td>
<td><span style="color:#993300;">STABLE</span></td>
</tr>
</tbody>
</table>

Now if you can't any of the stable WebServer, you can still use WebSockets. All you need to do is to write a Servlet's Filter that will detect the WebSocket version and force Safari to downgrade to another transport. Server Sides Events, long-polling, http streaming, JSONP or polling can then be used in that scenario to reconnect. With Atmosphere JQuery PlugIn, the reconnect is done transparently, e.g the Safari no special code needed. The Atmosphere Filter looks like:
```java
    @Override
    public void init(FilterConfig filterConfig) throws ServletException {
        String draft = filterConfig
            .getInitParameter(ApplicationConfig.WEB_SOCKET_BANNED_VERSION);
        if (draft != null) {
            bannedVersion = draft.split(",");
            logger.debug("Blocked WebSocket Draft version {}", draft);
        }
    }

    @Override
    public void doFilter(ServletRequest request, 
                         ServletResponse response, 
                         FilterChain chain) 
        throws IOException, ServletException {

        HttpServletRequest r = HttpServletRequest.class.cast(request);
        if (Utils.webSocketEnabled(r)) {
            int draft =r.getIntHeader("Sec-WebSocket-Version");
            if (draft &lt; 0) {
                draft = r.getIntHeader("Sec-WebSocket-Draft");
            }

            if (bannedVersion != null) {
                for (String s : bannedVersion) {
                    if (Integer.parseInt(s) == draft) {
                       HttpServletResponse.class.cast(response) 
                           .sendError(501, "Websocket protocol not supported"); 
                       return;
                    }
                }
            }
        }
        chain.doFilter(request, response);
    }
```
All you need to define, in web.xml, the version you don't want to support
```xml
    <description>Atmosphere Chat</description>
    <display-name>Atmosphere Chat</display-name>
    <servlet>
        <description>AtmosphereServlet</description>
        <servlet-name>AtmosphereServlet</servlet-name>
        <servlet-class>org.atmosphere.cpr.AtmosphereServlet</servlet-class>
        <init-param>
          <param-name>org.atmosphere.websocket.bannedVersion</param-name>
          <param-value>-1</param-value>
        </init-param>
        <!-- Use it with mvn jetty:run -->
        <load-on-startup>0</load-on-startup>
        <async-supported>true</async-supported>
    </servlet>
    <servlet-mapping>
        <servlet-name>AtmosphereServlet</servlet-name>
	<url-pattern>/*</url-pattern>
    </servlet-mapping>
    <filter>
        <filter-name>WebSocket</filter-name>
        <filter-class>org.atmosphere.websocket.WebSocketHandshakeFilter</filter-class>
    </filter>
    <filter-mapping>
        <filter-name>WebSocket</filter-name>
        <servlet-name>AtmosphereServlet</servlet-name>
    </filter-mapping>
```
