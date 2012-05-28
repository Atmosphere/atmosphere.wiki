## Introduction
The Atmosphere Framework is designed to make it easier to build Asynchronous Web applications that include a mix of WebSocket, Comet and RESTful behavior. The Atmosphere Framework is portable and can be deployed on _any Web Server that supports the Servlet Specification 2.3_. 

## Terminology

* **Suspend**: The action of suspending consist of telling the underlying Web Server to not commit the response, e.g. to not send back to the browser the final bytes the browser is waiting for before considering the request completed.
* **Resume**: The action of resuming consist of completing the response, e.g. committing the response by sending back to the browser the final bytes the browser is waiting for before considering the request completed.
* **Broadcast**: The action of broadcasting consists of producing a message and distributing that message to one or many suspended responses. The suspended response can then decide to discard the event or send it back to the browser.

## What is the Atmosphere Framework?
The Atmosphere Framework contains [several modules](https://github.com/Atmosphere/atmosphere/wiki/Atmosphere-PlugIns-and-Extensions), which can be used depending on your needs.  <font color="green">All modules are supporting Websockets and Comet Technique</font>. To decide which module is the most appropriate, take a look at this [blog](http://jfarcand.wordpress.com/2011/11/07/hitchiker-guide-to-the-atmosphere-framework-using-websocket-long-polling-and-http-streaming/)

*  <font color="blue">Atmosphere Runtime</font>: This module can be used to write POJO written in Java, Scala, JRuby or Groovy.  The main components are [AtmosphereHandler](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/cpr/AtmosphereHandler.html), [WebSocketHandler](http://atmosphere.github.com/atmosphere/apidocs/index.html?org/atmosphere/websocket/WebSocketHandler.html) and [Meteor](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/cpr/Meteor.html). An AtmosphereHandler can be used to suspend, resume and broadcast. A Meteor can be used with existing Servlet or Servlet based technology like JSP, JSF, Struts, etc.
*  <font color="blue">Atmosphere Jersey</font>: This module can be used to write REST & Asynchronous Web application.  The REST engine used is [Jersey](http://jersey.java.net/). 
*  <font color="blue">Atmosphere GWT</font>: Atmosphere extension for the [GWT](https://developers.google.com/web-toolkit/) framework.

## Installing Atmosphere
[Getting Started](https://github.com/Atmosphere/atmosphere/wiki/Installing-Atmosphere)

## <font color="red">Known WebServer Issues</font>
* [Tomcat WebSockets Issues](https://github.com/Atmosphere/atmosphere/wiki/Tomcat-WebSockets-issues-and-workaround)
* [GlassFish WebSockets Issues](https://github.com/Atmosphere/atmosphere/wiki/GlassFish-WebSocket-Issues)
* [Safari WebSockets Issues](https://github.com/Atmosphere/atmosphere/wiki/Safari-and-WebSockets-Issues)

## <font color="green">Getting Started</font>
* [Using Atmosphere Jersey API](https://github.com/Atmosphere/atmosphere/wiki/Getting-Started-with-The-Atmosphere-Framework-and-WebSocket)
* [Using Meteor API](https://github.com/Atmosphere/atmosphere/wiki/Getting-Started-with-Meteor,-WebSocket-and-Long-Polling)
* [Using AtmosphereHandler API](https://github.com/Atmosphere/atmosphere/wiki/Getting-Started-with-AtmosphereHandler,-WebSocket-and-Long-Polling)
* [Tricks and Tips](https://github.com/Atmosphere/atmosphere/wiki/Tricks-and-Tips)

## <font color="green">Must Read</font>
* [Picking the right Atmosphere API](http://jfarcand.wordpress.com/2011/11/07/hitchiker-guide-to-the-atmosphere-framework-using-websocket-long-polling-and-http-streaming/)
* [Understanding AtmosphereResource](https://github.com/Atmosphere/atmosphere/wiki/Understanding-AtmosphereResource)
* [Understanding Broadcaster](https://github.com/Atmosphere/atmosphere/wiki/Understanding-Broadcaster)
* [Understanding BroadcasterCache](https://github.com/Atmosphere/atmosphere/wiki/Understanding-BroadcasterCache)
* [Understanding BroadcastFilter](https://github.com/Atmosphere/atmosphere/wiki/Understanding-BroadcastFilter)
* [Understanding Atmosphere's events listeners](https://github.com/Atmosphere/atmosphere/wiki/Configuring-Atmosphere-Listener)

## <font color="green">API</font>
* Server Side: [javadoc API](http://atmosphere.github.com/atmosphere/apidocs/)
* Server Side: [atmosphere.xml and web.xml configuration](https://github.com/Atmosphere/atmosphere/wiki/Configuring-Atmosphere-using-the-web.xml-or-atmosphere.xml)
* Client Side:  [atmosphere.js API](https://github.com/Atmosphere/atmosphere/wiki/jQuery.atmosphere.js-API)

## <font color="green">References</font> 
* [Getting Started with the Sample](https://github.com/Atmosphere/atmosphere/wiki/Getting-Started-with-the-samples)
* [Supported WebServers and Browsers](https://github.com/Atmosphere/atmosphere/wiki/Supported-WebServers-and-Browsers)
* [Atmosphere PlugIns and Extensions](https://github.com/Atmosphere/atmosphere/wiki/Atmosphere-PlugIns-and-Extensions)

## <font color="green">Advanced Topics</font>
* [Using AtmosphereInterceptor to customize Atmosphere Framework](https://github.com/Atmosphere/atmosphere/wiki/Using-AtmosphereInterceptor-to-customize-Atmosphere-Framework-Dispatch-Mechanism)
* [Writing WebSocket sub protocol](https://github.com/Atmosphere/atmosphere/wiki/Writing-WebSocket-Sub-Protocol)

## <font color="green">News</font>
* Introducing [SwaggerSocket](http://jfarcand.wordpress.com/2012/04/26/transparently-adding-websockets-to-your-application-using-swaggersocket/)
* [Migrating Atmosphere 0.x to 0.9](https://github.com/Atmosphere/atmosphere/wiki/Migrating-your-Atmosphere-0.x-to-0.9-new-API)

## <font color="green">External Documentations</font> 
* [Getting started with Atmosphere](http://www.ncolomer.net/2012/03/comewebsocket-introducing-the-atmosphere-framework/)
* [jquery-socket and Atmosphere](https://github.com/flowersinthesand/jquery-socket/wiki/Sample)
* [Spring, WebSocket and Atmosphere](https://github.com/ghillert/atmosphere-spring-web-mvc)

<script type="text/javascript">

  var _gaq = _gaq || [];
  _gaq.push(['_setAccount', 'UA-31990725-1']);
  _gaq.push(['_trackPageview']);

  (function() {
    var ga = document.createElement('script'); ga.type = 'text/javascript'; ga.async = true;
    ga.src = ('https:' == document.location.protocol ? 'https://ssl' : 'http://www') + '.google-analytics.com/ga.js';
    var s = document.getElementsByTagName('script')[0]; s.parentNode.insertBefore(ga, s);
  })();

</script>
