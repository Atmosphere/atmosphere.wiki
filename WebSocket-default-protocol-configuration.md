If you are planning to use WebSocket with Atmosphere, make sure you understand the following fact: when a Websocket message is received, the message is translated, by default, to a fake HTTP request. By default, the method is a **POST** and the content-type is set to **text/plain**. You can change the default by adding, in your web/application.xml:
```xml
        <init-param>
            <param-name>org.atmosphere.websocket.messageContentType</param-name>
            <param-value>..content-type...</param-value>
        </init-param>
        <init-param>
            <param-name>org.atmosphere.websocket.messageMethod</param-name>
            <param-value>...METHOD...</param-value>
        </init-param>
```