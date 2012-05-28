The [Meteor](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/cpr/Meteor.html) API is an high level wrapper around an [AtmosphereHandler](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/cpr/AtmosphereHandler.html) and targeted at Servlet based application. A Meteor uses a special implementation of the AtmosphereHandler API called [ReflectorServletProcessor](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/handler/ReflectorServletProcessor.html) to deliver Atmosphere's events via a single and unified Meteor API. 

You can retrieve Meteor, from any Servlet Based implementation, by simply doing:
```java
  Meteor m = Meteor.build(httpServletRequest);
```
You can suspend, resume and broadcast from a Meteor and also attach events listeners. See this [document](https://github.com/Atmosphere/atmosphere/wiki/Getting-Started-with-Meteor,-WebSocket-and-Long-Polling) for a Meteor introduction.