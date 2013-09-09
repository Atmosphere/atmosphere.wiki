The Tomcat WebSocket implementation is new and contains some issues. If you are using Atmosphere 1.0.0, make sure you read the following:

[Connection gets closed after 20000](https://issues.apache.org/bugzilla/show_bug.cgi?id=53074)
Workaround: Increase the value of connectionTimeout of the connector in server.xml Fixed in Tomcat 7.0.30 and up.

[Sporadic NPE](https://issues.apache.org/bugzilla/show_bug.cgi?id=53075)
Workaround: No workaround, Atmosphere will handle the disconnection and recover from it)

[ClassCastException with Spring](https://issues.apache.org/bugzilla/show_bug.cgi?id=53067)
Workaround: Upgrade Atmosphere 2.0.0

[Firefox 10, Safari 5.x doesn't work with Tomcat 7.0.27 and up](https://github.com/Atmosphere/atmosphere/wiki/Safari-and-WebSockets-Issues)

[onDisconnect not called on Win X64](https://issues.apache.org/bugzilla/show_bug.cgi?id=54022)

[NIO Thread locked](https://issues.apache.org/bugzilla/show_bug.cgi?id=55267)

[WebSocket locked](https://issues.apache.org/bugzilla/show_bug.cgi?id=55524)