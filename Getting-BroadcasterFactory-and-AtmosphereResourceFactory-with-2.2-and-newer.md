With the release of Atmosphere 2.2.0, the static getters `BroadcasterFactory.getDefault()` and `AtmosphereResourceFactory.getDefault()` have been deprecated. From now on you should get `BroadcasterFactory` and `AtmosphereResourceFactory` instances from an `AtmosphereFramework` instance instead.

`AtmosphereFramework` itself is available from eg. `AtmosphereServlet`.