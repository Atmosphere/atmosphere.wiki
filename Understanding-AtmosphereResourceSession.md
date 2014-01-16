You can use an `AtmosphereResourceSession` to store serverside attributes against an `AtmosphereResource`. The `AtmosphereResourceSession` lives from the time it is created until the client disconnects. `AtmosphereResourceSession` instances are managed by the `AtmosphereResourceSessionFactory`.

eg:

```java
public void setSessionValue(AtmosphereResource resource, String attributeName, Object attributeValue) {
   AtmosphereResourceSessionFactory factory = AtmosphereResourceSessionFactory.getDefault();
   AtmosphereResourceSession session = factory.getSession(resource);
   session.setAttribute(attributeName, attributeValue);
}

public Object getSessionValue(AtmosphereResource resource, String attributeName) {
   AtmosphereResourceSessionFactory factory = AtmosphereResourceSessionFactory.getDefault();
   AtmosphereResourceSession session = factory.getSession(resource, false);
   return session == null ? null : session.getAttribute(attributeName);
}
```