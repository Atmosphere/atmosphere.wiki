
## What is the Atmosphere Framework?
The Atmosphere Framework contains [several modules](https://github.com/Atmosphere/atmosphere/wiki/Atmosphere-PlugIns-and-Extensions), which can be used depending on your needs.  <font color="green">All modules are supporting Websockets and Comet Technique</font>. To decide which module is the most appropriate, take a look at this [blog](http://jfarcand.wordpress.com/2011/11/07/hitchiker-guide-to-the-atmosphere-framework-using-websocket-long-polling-and-http-streaming/)

*  <font color="blue">Atmosphere Runtime</font>: This module can be used to write POJO written in Java, Scala, JRuby or Groovy.  The main components are [AtmosphereHandler](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/cpr/AtmosphereHandler.html), [WebSocketHandler](http://atmosphere.github.com/atmosphere/apidocs/index.html?org/atmosphere/websocket/WebSocketHandler.html) and [Meteor](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/cpr/Meteor.html). An AtmosphereHandler can be used to suspend, resume and broadcast. A Meteor can be used with existing Servlet or Servlet based technology like JSP, JSF, Struts, etc.
*  <font color="blue">Atmosphere Jersey</font>: This module can be used to write REST & Asynchronous Web application.  The REST engine used is [Jersey](http://jersey.java.net/). 
*  <font color="blue">Atmosphere GWT</font>: Atmosphere extension for the [GWT](https://developers.google.com/web-toolkit/) framework.
## Terminology

* **Suspend**: The action of suspending consist of telling the underlying Web Server to not commit the response, e.g. to not send back to the browser the final bytes the browser is waiting for before considering the request completed.
* **Resume**: The action of resuming consist of completing the response, e.g. committing the response by sending back to the browser the final bytes the browser is waiting for before considering the request completed.
* **Broadcast**: The action of broadcasting consists of producing a message and distributing that message to one or many suspended responses. The suspended response can then decide to discard the event or send it back to the browser.
