The [Meteor](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/cpr/Meteor.html) API is a high level wrapper around an [AtmosphereHandler](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/cpr/AtmosphereHandler.html) and targeted at Servlet based applications. A Meteor uses a special implementation of the AtmosphereHandler API called [ReflectorServletProcessor](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/handler/ReflectorServletProcessor.html) to deliver Atmosphere's events via a single and unified Meteor API. 

You can retrieve Meteor, from any Servlet based implementation, simply by doing:
```java
  Meteor m = Meteor.build(httpServletRequest);
```
You can suspend, resume and broadcast from a Meteor and also attach events listeners. See this [document](https://github.com/Atmosphere/atmosphere/wiki/Getting-Started-with-Meteor,-WebSocket-and-Long-Polling) for a Meteor introduction.