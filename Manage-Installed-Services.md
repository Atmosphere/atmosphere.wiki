Atmosphere comes with several services (interceptors, broadcaster, broadcaster cache, filters, etc). Sometime, default services are not required for your application and/or you need to install default one. This topic focuses on configurations points that help you to deal with installed services.

### XML configuration

Key parameters should be kept in mind when configuring atmosphere with [xml](https://github.com/Atmosphere/atmosphere/wiki/Configuring-Atmosphere-using-the-web.xml-or-atmosphere.xml):
- [Auto detect broadcaster](http://atmosphere.github.io/atmosphere/apidocs/org/atmosphere/cpr/ApplicationConfig.html#AUTODETECT_BROADCASTER): by default, broadcaster provided by plugins are scanned (hazelcast, redis, rmi, etc). If you don't use one of them, you can disabled it.
- [Disable default interceptor](http://atmosphere.github.io/atmosphere/apidocs/org/atmosphere/cpr/ApplicationConfig.html#DISABLE_ATMOSPHEREINTERCEPTOR): by default, many interceptors are installed by default. You can install some of them manually when you configured atmosphere to not install them by default.
- [Disable interceptors](http://atmosphere.github.io/atmosphere/apidocs/org/atmosphere/cpr/ApplicationConfig.html#DISABLE_ATMOSPHEREINTERCEPTORS): You can exclude some default interceptors from installation step.
- [Install broadcast filters](http://atmosphere.github.io/atmosphere/apidocs/org/atmosphere/cpr/ApplicationConfig.html#BROADCAST_FILTER_CLASSES): you can install manually any broadcast filter by specifying the class name.
- [Install broadcast cache](http://atmosphere.github.io/atmosphere/apidocs/org/atmosphere/cpr/ApplicationConfig.html#BROADCASTER_CACHE): you can install manually any broadcaster cache by specifying the class name.
- [Install broadcaster](http://atmosphere.github.io/atmosphere/apidocs/org/atmosphere/cpr/ApplicationConfig.html#BROADCASTER_CLASS): you can install manually any broadcaster by specifying the class name.
- [Install broadcaster factory](http://atmosphere.github.io/atmosphere/apidocs/org/atmosphere/cpr/ApplicationConfig.html#BROADCASTER_FACTORY): you can install manually any broadcaster factory by specifying the class name.
