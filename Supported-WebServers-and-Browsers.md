##Supported Servers

The following table describes what Atmosphere supports. Currently Atmosphere can emulate Comet when native Comet support is not available (Websocket emulation is not yet supported).

* NC: Native Comet (The WebServer has API for Comet)
* NWS: Native WebSockets (The WebServer has API for WebSocket)
* W: WebSockets 
* LP: Long-Polling
* HS: Http Streaming
* J: JSONP
* SSE: Server-Sent Events 

<table>
    <tr>
        <td>Server</td>
        <td>Version</td>
        <td>NC</td>
        <td>NWS</td>
        <td>W</td>
        <td>LP</td>
        <td>HS</td>
        <td>J</td>
        <td>SSE</td>
    </tr>
    <tr>
        <td>Netty</td>
        <td>3.3.x</td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
    </tr>
    <tr>
        <td>Jetty</td>
        <td>5.x</td>
        <td></td>
        <td></td>
        <td></td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
    </tr>
    <tr>
        <td>Jetty</td>
        <td>6.x</td>
        <td>X</td>
        <td></td>
        <td></td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
    </tr>
    <tr>
        <td>Jetty</td>
        <td>7.x</td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
    </tr>
    <tr>
        <td>Jetty</td>
        <td>8.x</td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
    </tr>
    <tr>
        <td>Jetty</td>
        <td>9.x</td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
    </tr>
    <tr>
        <td>GlassFish</td>
        <td>2.x</td>
        <td>X</td>
        <td> </td>
        <td> </td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
    </tr>
    <tr>
        <td>GlassFish</td>
        <td>3.x to 3.1.1</td>
        <td>X</td>
        <td> </td>
        <td> </td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
    </tr>
    <tr>
        <td>GlassFish</td>
        <td>3.1.2</td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
    </tr>
    <tr>
        <td>GlassFish</td>
        <td>4.x</td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
    </tr>
    <tr>
        <td>Tomcat</td>
        <td>5.x</td>
        <td> </td>
        <td> </td>
        <td> </td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
    </tr>
    <tr>
        <td>Tomcat</td>
        <td>6.x</td>
        <td>X</td>
        <td> </td>
        <td> </td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
    </tr>
    <tr>
        <td>Tomcat</td>
        <td>7.0.26 and lower</td>
        <td>X</td>
        <td> </td>
        <td> </td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
    </tr>
    <tr>
        <td>Tomcat</td>
        <td>7.0.27 and up</td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
    </tr>
    <tr>
        <td>Tomcat</td>
        <td>8.x below 8.5</td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
    </tr>
    <tr>
        <td>Tomcat</td>
        <td>8.5 and up</td>
        <td> </td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
    </tr>
    <tr>
        <td>JBoss</td>
        <td>5.x</td>
        <td> </td>
        <td> </td>
        <td> </td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
    </tr>
    <tr>
        <td>JBoss</td>
        <td>6.x</td>
        <td>X</td>
        <td> </td>
        <td> </td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
    </tr>
    <tr>
        <td>JBoss</td>
        <td>7.x</td>
        <td>X</td>
        <td> </td>
        <td> </td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
    </tr>
    <tr>
        <td>JBoss</td>
        <td>7.2+</td>
        <td>X</td>
        <td>X</td>
        <td> </td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
    </tr>
    <tr>
        <td>JBoss EAP</td>
        <td>6.2+</td>
        <td>X</td>
        <td>X</td>
        <td> </td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
    </tr>
    <tr>
        <td>Wildfly</td>
        <td>8.x</td>
        <td>X</td>
        <td> </td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
    </tr>
    <tr>
        <td>WebLogic</td>
        <td>10.x</td>
        <td>X</td>
        <td> </td>
        <td> </td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
    </tr>
    <tr>
        <td>WebLogic</td>
        <td>11.x and Up</td>
        <td>X</td>
        <td> </td>
        <td> </td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
    </tr>
    <tr>
        <td>WebLogic</td>
        <td>12.x</td>
        <td>X</td>
        <td> </td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
    </tr>
    <tr>
        <td>Resin</td>
        <td>2.x</td>
        <td> </td>
        <td> </td>
        <td> </td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
    </tr>
    <tr>
        <td>Resin</td>
        <td>3.x</td>
        <td>X</td>
        <td> </td>
        <td> </td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
    </tr>
    <tr>
        <td>WebSphere</td>
        <td>7.x</td>
        <td> </td>
        <td> </td>
        <td> </td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
    </tr>
    <tr>
        <td>WebSphere</td>
        <td>8.x</td>
        <td>X</td>
        <td> </td>
        <td> </td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
    </tr>
</table>

## Supported Browsers
The current list of Browsers have been tested with Atmosphere using the [atmosphere.js](https://github.com/Atmosphere/atmosphere-javascript/blob/master/modules/javascript/src/main/webapp/javascript/atmosphere.js) Javascript library and the transport they supports.

<table>
    <tr>
        <td>Browser</td>
        <td>Version</td>
        <td>WebSockets</td>
        <td>Long-Polling</td>
        <td>Http Streaming</td>
        <td>JSONP</td>
        <td>Server-Sent Events</td>
    </tr>
    <tr>
        <td>Firefox</td>
        <td>3.x to 8.x</td>
        <td></td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
        <td> </td>
    </tr>
    <tr>
        <td>Firefox</td>
        <td>9.x and higher</td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
    </tr>
    <tr>
        <td>Chrome</td>
        <td>12.x and lower</td>
        <td> </td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
    </tr>
    <tr>
        <td>Chrome</td>
        <td>13.x and higher</td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
    </tr>
    <tr>
        <td>Internet Explorer</td>
        <td>6x to 9.x</td>
        <td></td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
        <td> </td>
    </tr>
    <tr>
        <td>Internet Explorer</td>
        <td>10.x and higher</td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
        <td> </td>
    </tr>
    <tr>
        <td>Opera</td>
        <td>10.x and lower</td>
        <td> </td>
        <td>X</td>
        <td> </td>
        <td>X</td>
        <td>X</td>
    </tr>
    <tr>
        <td>Opera</td>
        <td>11.x and higher</td>
        <td>X</td>
        <td>X</td>
        <td> </td>
        <td>X</td>
        <td>X</td>
    </tr>
    <tr>
        <td>Safari</td>
        <td>4.x</td>
        <td> </td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
    </tr>
    <tr>
        <td>Safari</td>
        <td>5.x and higher/td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
    </tr>
    <tr>
        <td>Android</td>
        <td>2.x and up</td>
        <td> </td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
        <td> </td>
    </tr>
    <tr>
        <td>Safari (iOS)</td>
        <td>1.x to 4.x</td>
        <td> </td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
        <td> </td>
    </tr>
    <tr>
        <td>Safari (iOS)</td>
        <td>5.x and higher</td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
        <td>X</td>
        <td> </td>
    </tr>
</table>