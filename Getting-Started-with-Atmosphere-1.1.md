The Atmosphere Framework is a Java/Javascript framework which the creation of portable asynchronous application using Groovy, Scala and Java. The Atmosphere Framework ships with a Javascript component supporting all modern browsers, and several server components supporting all major Java based WebServer.  The aim of the framework is to allow a developer to write an application and let the framework discover the best communication channel between the client and the server, transparently. 

For example, a developer can write an application that will use the WebSocket protocol when used with a browser/server who support the protocol, and transparently fall back to HTTP in case the WebSocket protocol isn’t supported. For example, an Atmosphere application will works fine with Internet Explorer 6/7/8/9 using http, and will use the WebSocket protocol when used with Internet Explorer 10.

To see the power of Atmosphere, let’s build a simple chat application. Let’s assume our chat only support a single chat room to make the logic simpler. 

First, let’s write the server side component. Atmosphere support four components:
* atmosphere-runtime: the core module of Atmosphere. All other module builds on top of this one. This module expose two simple API for building application: AtmosphereHandler and Meteor. The AtmosphereHandler is a simple interface to implements, where the Meteor API is a class that can be retrieved/injected in Servlets based application.
* atmosphere-jersey: An extension to the Jersey REST framework. This module exposes new set of annotations exposing the Atmosphere’s runtime functionality.
* atmosphere-gwt: An extension to the GWT framework. 

For this article I will use the atmosphere-runtime to demonstrate how simple it is to write a simple asynchronous application. Let’s start with the server component using an AtmosphereHandler.  The AtmosphereHandler is defined as:
```java
public interface AtmosphereHandler {

    void onRequest(AtmosphereResource resource) throws IOException;

    void onStateChange(AtmosphereResourceEvent event) throws IOException;

    void destroy();
}
```
The onRequest method is called every time a request gets mapped to the path associated with the AtmosphereHandler. The path is defined by annotating an an implementation of AtmosphereHandler
```java
@AtmosphereHandlerService(path = “/<path>”)
```
In Atmosphere, an AtmosphereResource represents a physical connection. An AtmosphereResource can be used to retrieve information about the request, execute action on the response, etc. and more important, used to suspend the connection during the onRequest execution. A WebServer needs to be advised when a connection needs to stay open for future actions, e.g. for WebSockets, upgrade the connection to support the protocol, for http (streaming, long-polling, jsonp or server side events) keep the connection open for future action. 

Image_1

The onStateChange method will be invoked by Atmosphere when
* A Broadcast operation occurs and an action needs to be taken. A Broadcaster always initiates a broadcast operation. A Broadcaster can be seen as channel of communication. An application can create many communication channels and retrieve them using the BroadcasterFactory class. An AtmosphereResource is always associated with one or several Broadcaster. Broadcasters can also we seen as event queue where you can listen and get notified every time a new events get broadcasted. Broadcast can happens from an onRequest, onStateChange or anywhere on the server side.
* The connection has been closed or timed out (no activity occurs on it).

Visually it can be seen as:
Finally, the destroy method will be called when Atmosphere is un deployed or stopped.

Complicated? Fortunately for us, The framework ships with AtmosphereHandlers that can be used in almost all scenario and allow a developer focus on the application logic, and already handles the connection life cycle . Let’s use the OnMessage<T> AtmosphereHandler to write our application:
```java
  1 @AtmosphereHandlerService(
  2         path="/chat",
  3         interceptors = {AtmosphereResourceLifecycleInterceptor.class,
  4                                  BroadcastOnPostAtmosphereInterceptor.class})
  5 public class ChatRoom extends OnMessage<String> {
  6 
  7     private final ObjectMapper mapper = new ObjectMapper();
  8     
  9      @Override
 10     public void onMessage(AtmosphereResponse response, String message) throws IOException {
 11         response.getWriter()
                     .write(mapper.writeValueAsString(mapper.readValue(message, Data.class)));
 12     }   
 13  }   
```
The main idea here is to delegate as much as possible the connection life cycle to Atmosphere’s ready to use component. First, we annotate the ChatRoom class with the @AtmosphereHandlerService annotation and define the path and the interceptors. AtmosphereInterceptors can be seen as Filter that always gets invoked before and after AtmosphereHandler#onRequest. AtmosphereInterceptor are useful for manipulating the request/response, handle the life cycle, etc. For example, the suspend and broadcast

Image_2


As described above, two interceptors can be used to first, suspend the request (AtmosphereResourceLifeCycleInterceptor), and second broadcast the data received on every POST (BroadcastOnPostAtmosphereInterceptor).  Great, we can focus only on the application’s logic. 

Now instead of writing our own complete AtmosphereHandler, we extend the OnMessage<T> handler, which delegate the broadcast operation to the onMessage method (line 10).  For our chat application, it just means we write what we receive (line 11). If we have 50 connected users, that means the onMessage will be called 50 times so the 50 users gets the message. 

We are using JSON between the client and the server. The client sent:
```js
 {"message":"Hello World","author":"John Doe"}
```
and the server sent back to the connected browsers
```js
{"message":"Hello World","author":"John Doe","time":1348578675087}
```
On line 11 we use the Jackson library for reading the message and write it back, augmented with the time the message got received. The Data class is just a simple POJO:
```java
    public final static class Data {

        private String message;
        private String author;
        private long time;

        public Data() {
            this("","");
        }

        public Data(String author, String message) {
            this.author = author;
            this.message = message;
            this.time = new Date().getTime();
        }

        public String getMessage() {
            return message;
        }

        public String getAuthor() {
            return author;
        }

        public void setAuthor(String author) {
            this.author = author;
        }

        public void setMessage(String message) {
            this.message = message;
        }

        public long getTime() {
            return time;
        }

        public void setTime(long time) {
            this.time = time;
        }

    }
```
That’s it for the server side.  Now let’s use the atmosphere.js to write the client side. First, let’s look at the code:
```js
  1 $(function () {
  2     "use strict";
  3 
  4     var header = $('#header');
  5     var content = $('#content');
  6     var input = $('#input');
  7     var status = $('#status');
  8     var myName = false;
  9     var author = null;
 10     var logged = false;
 11     var socket = $.atmosphere;
 12     var subSocket;
 13     var transport = 'websocket';
 14 
 15     // We are now ready to cut the request
 16     var request = { url: document.location.toString() + 'chat',
 17         contentType : "application/json",
 18         trackMessageSize: true,
 19         shared : true,
 20         transport : transport ,
 22         fallbackTransport: 'long-polling'};
 23 
 24     request.onOpen = function(response) {
 25         content.html($('<p>', { text: 'Atmosphere connected using ' + response.transport }));
 26         input.removeAttr('disabled').focus();
 27         status.text('Choose name:');
 28         transport = response.transport;
 29         
 30         if (response.transport == "local") {
 31             subSocket.pushLocal("Name?");
 32         }   
 33     };  
 34     
 35     request.onTransportFailure = function(errorMsg, request) {
 36         jQuery.atmosphere.info(errorMsg);
 37         if (window.EventSource) {
 38             request.fallbackTransport = "sse";
 39             transport = "see";
 40         }   
 41         header.html($('<h3>', { text: 'Atmosphere Chat. Default transport is WebSocket, fallback is ' + request.fallbackTransport }));
 42     };  
 43     
 44     request.onMessage = function (response) {
 45     
 46         // We need to be logged first.
 47         if (!myName) return;
 48         
 49         var message = response.responseBody;
 50         try {
 51             var json = jQuery.parseJSON(message);
 52         } catch (e) {
 53             console.log('This doesn\'t look like a valid JSON: ', message.data);
 54             return;
 55         }   
 56         
 57         if (!logged) {
 58             logged = true;
 59             status.text(myName + ': ').css('color', 'blue');
 60             input.removeAttr('disabled').focus();
 61             subSocket.pushLocal(myName);
 62         } else {
 63             input.removeAttr('disabled');
 64             
 65             var me = json.author == author;
 66             var date = typeof(json.time) == 'string' ? parseInt(json.time) : json.time;
 67             addMessage(json.author, json.message, me ? 'blue' : 'black', new Date(date));
 68         }   
 69     };  
 70     
 71     request.onClose = function(response) {
 72         logged = false;
 73     }   
 74     
 75     subSocket = socket.subscribe(request);
 76     
 77     input.keydown(function(e) {
 78         if (e.keyCode === 13) {
 79             var msg = $(this).val();
80             if (author == null) {
 81                 author = msg;
 82             }
 83                 
 84             subSocket.push(jQuery.stringifyJSON({ author: author, message: msg }));
 85             $(this).val('');
 86             
 87             input.attr('disabled', 'disabled');
 88             if (myName === false) {
 89                 myName = msg;
 90             }
 91         }       
 92     });     
 93         
 94     function addMessage(author, message, color, datetime) {
 95         content.append('<p><span style="color:' + color + '">' + author + '</span> @ ' +
 96             + (datetime.getHours() < 10 ? '0' + datetime.getHours() : datetime.getHours()) + ':'
 97             + (datetime.getMinutes() < 10 ? '0' + datetime.getMinutes() : datetime.getMinutes())
 98             + ': ' + message + '</p>'); 
 99     }       
100 });  
```
There is a lot of extra in the code above so let’s only describe the atmosphere.js important parts.   First, we initialize a connection (called socket in the code)
```js
 var socket = $.atmosphere;
```
Next step is to define some functions callback. For this article, let’s define only a subset one. First, we define an onOpen function that gets invoked when the underlying transport is connected to the server (line 24). There we just display the transport that was used for connecting to the server. The transport is specified on the request object, which is defined as:
```js
 var request = { url: document.location.toString() + 'chat',
          contentType : "application/json",
          transport : transport ,
          fallbackTransport: 'long-polling'};
```
Here we want to use the websocket transport by default, and fallback to long-polling in case websocket is not supported either by the browser, or the server. In our onOpen function we just display which transport was used. Note that you can also change the transport when websocket is failing by adding an onTransportFailure function
```js
   request.onTransportFailure = function(errorMsg, request) {
        if (window.EventSource) {
            request.fallbackTransport = "sse";
            transport = "see";
        }   
```
Here for demonstration purpose we look for the EventSource object (HTML5 Server Sides Events) and if available switch the transport to use it. The beauty here is you don’t need to use special API, all transport are handled the same way using the atmosphere.js. 

Next we define the onMessage function, which will be invoked everytime we receive data from the server
```js
   request.onMessage = function (response) {
      …..
   }
```
Here we just display the received message. To connect and send data to the server, all we need to do is to invoke
```js
subSocket = socket.subscribe(request);
```
Once subscribed, we are ready so receive and send data. To send data, we are using the subSocket object returned from the subscribe operation. If the websocket transport is in use, the subSocket will reference the websocket connection (because the protocol is bi-directional), where for all other transport a new connection will be opened every time the push operation is called:
```js
subSocket.push(jQuery.stringifyJSON({ author: author, message: msg }));
```
Next, let’s add support for a really nice Atmosphere’s feature, which is the ability to share a connection amongst open windows/tabs. All you need to do in Atmosphere is to set the shared variable to true when doing a request:
```js
var request = { url: document.location.toString() + 'chat',
          contentType : "application/json",
          transport : transport ,
          shared : true,
          fallbackTransport: 'long-polling'};
```
Now every time a new windows or tabs gets opened and the same page opened, the connection will be shared. To get notified when the “master” tabs/windows (the open that opened first), just implement the 
```js
    request.onLocalMessage = function(message) {
      ….
    }
```
Tabs/Windows can also communicate directly by using the 
```js 
    subSocket.pushLocal(…)
```
function. 

That’s it, we now have a fully functional chat application. But there is two problems with the current application. The first one is related to Proxy/Firewall. Some Proxy/Firewall doesn’t allow a connection to stay inactive for some times, and usually the connection gets closed automatically by the Proxy. For a suspended connection, it means the client will have to reconnect every time a connection gets closed. One possible solution is to keep the suspended connection active by sending some bytes between the client and the server.

Fortunately for us, all we need to do is to add the HeartbeatInterceptor, which will keep the connection active for us, transparently:
```java
  1 @AtmosphereHandlerService(
  2         path = "/chat",
  3         interceptors = {AtmosphereResourceLifecycleInterceptor.class,
  4                                  BroadcastOnPostAtmosphereInterceptor.class,
  5                                  HeartbeatInterceptor.class})
  6 public class ChatRoom extends OnMessage<String> {
```
Now the HeartbeatInterceptor will periodically write bytes (whitespace) to the connection to keep it active. Unfortunately, there are still Proxies that could close the connection after some times (connection active or not) or a network issue could arise and the browser will have to reconnect. During the process of reconnect a broadcast operation can always happen and the browser may never get the broadcast because the connection in the process of connecting. Under that scenario it will means the browser has missed a message(or lost it). For some application it may not be problematic, but for some missing message is a major issue. 

Fortunately Atmosphere support the concept of BroadcasterCache. Installing a BroadcasterCache will allow a Browser to never miss/loose messages. When the Browser reconnection, Atmosphere will always look in the cache and make sure all messages that occurred during the reconnection time are send back to the browser. The BroadcasterCache API is pluggable and Atmosphere ships with ready to use implementation. Hence, for our Chat application, all we need to do is:
```java
 1 @AtmosphereHandlerService(
  2         path = "/chat",
  3         broadcasterCache = HeaderBroadcasterCache.class,
  4         interceptors = {AtmosphereResourceLifecycleInterceptor.class,
  5                                  BroadcastOnPostAtmosphereInterceptor.class,
  6                                  HeartbeatInterceptor.class})
  7 public class ChatAtmosphereHandler extends OnMessage<String> {
```
Our application is now guarantee to never miss/loose messages. 

The second issue we need to address is intermixed messages, e.g. depending on the WebServer used, the Browser may receive two messages in one chunk, one and an half messages, etc. This is problematic because let’s say we use JSON for encoding our message, the Browser will fail to decode messages that takes the form of:
```js
{"message":"Hello World","author":"John Doe","time":1348578675087}{"message":"Cool Man","author":"Foo Bar","time":1348578675087}
```
or
```js
{"message":"Hello World","author":"John Doe
```
or
```js
{"message":"Hello World","author":"John Doe","time":1348578675087}{"message":"Cool Man","author"
```
When the Browser is receiving such messages, it will fail to decode it
```js
var json = jQuery.parseJSON(message);
```
To solve the issue, we need to install the TrackMessageSizeInterceptor, which will add some hints to the message, and the Browser will be able to use those hints to make sure the atmosphere.js onMessage function is always invoked with a valid message
```java
  1 @AtmosphereHandlerService(
  2         path = "/chat",
  3         broadcasterCache = HeaderBroadcasterCache.class,
  4         interceptors = {AtmosphereResourceLifecycleInterceptor.class,
  5                                  BroadcastOnPostAtmosphereInterceptor.class,
  6                                  TrackMessageSizeInterceptor.class,
  7                                  HeartbeatInterceptor.class})
  8 public class ChatRoom extends OnMessage<String> {
```
On the client side, all we need to do is to set the trackMessageLength on the request object
```js
var request = { url: document.location.toString() + 'chat',
        contentType : "application/json",
        logLevel : 'debug',
        shared : true,
        transport : transport ,
        trackMessageLength : true,
        fallbackTransport: 'long-polling'};
```
We are now ready to deploy our application into the cloud…well, not yet. The next feature we need to support is how messages are getting distributed amongts servers when deployed in a Cloud. The problematic we needs to solve can be seems as below

Image_3

Under that scenario, when a broadcast action occurs on Tomcat Server 1, Tomcat Server 2 will never get the messages. For our application, that means some users won’t see other message, which is clearly a major issue. Not only for a chat, but for any application deployed into the Cloud we need  to solve that issue. Fortunately for us, Atmosphere supports “Cloud-Enabled” or “Cluster-enabled” Broadcaster that can be used to propage message between server instance. Atmosphere currently natively supports well known technology like Redis PubSub, Hazelcast, JGroups, JMS, XMPP (for example using Gmail servers). For this article, let’s use Redis PubSub:

Image_4

The Redis PubSub allow us to connect to a Redis instance and subscribe to some topic. For our application, all we need to do is to create a ‘chat’ topic and subscribe all our servers to it. Next we just need to tell our application to use the RedisBroadcaster instead of the normal Broadcaster. As simple as:
```java
 36 @AtmosphereHandlerService(
 37         path = "/chat",
 38         broadcasterCache = HeaderBroadcasterCache.class,
 39         broadcaster = RedisBroadcaster.class,
 40         interceptors = {AtmosphereResourceLifecycleInterceptor.class,
 41                                  BroadcastOnPostAtmosphereInterceptor.class,
 42                                  TrackMessageSizeInterceptor.class,
 43                                  HeartbeatInterceptor.class})
 44 public class ChatRoom extends OnMessage<String> {
```
By just adding the RedisBroadcaster we just enabled message sharing between server, making our chat application “Cloud-aware” in a single line. On the client side we don’t have to change anything.

We now have a fully functional application 
* Transparently supporting all existing WebServers
* Transparently supporting all existing Browsers
* Cloud/Cluster enabled

Now that you are a master with Atmosphere, you can use the @ManagedService annotation and let Atmosphere do all of this for you!
```java
@ManagedService(path = "/chat")
public class ChatAtmosphereHandler extends OnMessage<String> {

    private final ObjectMapper mapper = new ObjectMapper();

    /**
     * Echo the JSON Message we receives.
     * @param response an {@link AtmosphereResponse}
     * @param message  a message of type T
     * @throws IOException
     */
    @Override
    public void onMessage(AtmosphereResponse response, String message) throws IOException {
        response.getWriter().write(mapper.writeValueAsString(mapper.readValue(message, Data.class)));
    }

    public final static class Data {

        private String message;
        private String author;
        private long time;

        public Data() {
            this("", "");
        }

        public Data(String author, String message) {
            this.author = author;
            this.message = message;
            this.time = new Date().getTime();
        }

        public String getMessage() {
            return message;
        }

        public String getAuthor() {
            return author;
        }

        public void setAuthor(String author) {
            this.author = author;
        }

        public void setMessage(String message) {
            this.message = message;
        }

        public long getTime() {
            return time;
        }

        public void setTime(long time) {
            this.time = time;
        }

    }
}
```

Our application will first negociate the best transport to use between the client and the server. For example, assuming we deploy using Jetty 8, the following transport will be used

* Chrome 21 : WebSockets
* Internet Explorer 9 : Long-Polling
* FireFox 15: Server Side Events
* Safari/iOS 6: WebSockets
* Internet Explorer 10: WebSockets
* Android 2.3: Long-Polling
* FireFox 3.5 : Long-Polling

All of this transparently, allowing a developper to focus on the application instead of transport/portability issues.