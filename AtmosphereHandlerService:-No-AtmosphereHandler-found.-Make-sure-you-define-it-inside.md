If you see the following exception when using the @AtmosphereHandlerService exception
```java
[org.atmosphere.cpr.AsynchronousProcessor] No AtmosphereHandler found. 
Make sure you define it inside META-INF/atmosphere.xml 
or annotate using @AtmosphereHandlerService.
```
Make sure you have added the Annotation Processor to your WEB-INF/lib:
```xml
        <dependency>
            <groupId>eu.infomas</groupId>
            <artifactId>annotation-detector</artifactId>
            <version>3.0.`</version>
        </dependency>
```
If found, the following message will be displayed at deployment time
```java
Atmosphere is using org.atmosphere.cpr.DefaultAnnotationProcessor 
for processing annotations
```
If you did that and still see the exception, it means the Annotation Processor wasn't been able to find your AtmosphereHandler, try to add the following in your web.xml
```xml
        <init-param>
            <param-name>org.atmosphere.cpr.atmosphereHandlerPath</param-name>
            <param-value>PATH TO YOUR EXPLODED APPLICATION</param-value>
        </init-param>
```