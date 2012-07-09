By default, The Atmosphere Framework will send text message back to the client/browser. If you want to send bytes, just add, in your web.xml
```xml
        <init-param>
            <param-name>org.atmosphere.websocket.binaryWrite</param-name>
            <param-value>true</param-value>
        </init-param>
```