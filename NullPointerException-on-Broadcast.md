There is some scenarios where more than one thread start executing a broadcast operation. If the first thread broadcast and the connection is resumed by the browser or the server (closed), a WebServer can throw an exception like:
```java
INFO: 11:46:35.375 [Atmosphere-AsyncWrite-2] DEBUG o.atmosphere.cpr.DefaultBroadcaster - Failed to execute a write operation for Broadcaster 
java.lang.NullPointerException: null
at org.apache.catalina.connector.Request.setAttribute(Request.java:1689) ~[web-core.jar:3.1.2.1-SNAPSHOT]
at org.apache.catalina.connector.RequestFacade.setAttribute(RequestFacade.java:570) ~[web-core.jar:3.1.2.1-SNAPSHOT]
at org.atmosphere.cpr.AtmosphereRequest.setAttribute(AtmosphereRequest.java:531) ~[atmosphere-runtime-1.0.0.beta4.jar:1.0.0.beta4]
at org.atmosphere.cpr.DefaultBroadcaster.executeAsyncWrite(DefaultBroadcaster.java:731) ~[atmosphere-runtime-1.0.0.beta4.jar:1.0.0.beta4]
at org.atmosphere.cpr.DefaultBroadcaster$3.run(DefaultBroadcaster.java:793) ~[atmosphere-runtime-1.0.0.beta4.jar:1.0.0.beta4]
at java.util.concurrent.Executors$RunnableAdapter.call(Executors.java:441) [na:1.6.0_31]
at java.util.concurrent.FutureTask$Sync.innerRun(FutureTask.java:303) [na:1.6.0_31]
at java.util.concurrent.FutureTask.run(FutureTask.java:138) [na:1.6.0_31]
at java.util.concurrent.ThreadPoolExecutor$Worker.runTask(ThreadPoolExecutor.java:886) [na:1.6.0_31]
at java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:908) [na:1.6.0_31]
at java.lang.Thread.run(Thread.java:662) [na:1.6.0_31]
```
This exception is expected and properly handled by Atmosphere. The message may have been lost so it will be cached inside a BroadcasterCache (if one is installed). Most of the time the message will have been delivered successfully. 