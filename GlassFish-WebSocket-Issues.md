The GlassFish WebSocket implementation is new and contains some issues. If you are using Atmosphere 0.9, make sure you read the following:

***

[NullPointerException](http://java.net/jira/browse/GRIZZLY-1204) in com.sun.grizzly.arp.AsyncProcessorTask when closing websocket client connection [workaround](http://groups.google.com/group/atmosphere-framework/browse_thread/thread/aba3e1c63e15645)

WebSocket doesn't work [GLASSFISH-18681](http://java.net/jira/browse/GLASSFISH-18681) Workaround: Upgrade to 0.9.2