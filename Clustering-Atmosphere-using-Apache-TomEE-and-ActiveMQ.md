Clustering Atmosphere using Apache TomEE and ActiveMQ. First, just install [Apache TomEE](http://tomee.apache.org/apache-tomee.html), which, fortunalty for us, comes with ActiveMQ!. 

### Configure TomEE
Just edit `conf/tomee.xml` and add
```xml
        <Resource id="atmosphere" type="javax.jms.Topic" />
        <Resource id="MyJmsResourceAdapter" type="ActiveMQResourceAdapter">
                BrokerXmlConfig =  broker:(tcp://0.0.0.0:61616)
                ServerUrl       =  vm://localhost
        </Resource>

        <Resource id="atmosphereFactory" type="javax.jms.ConnectionFactory">
                ResourceAdapter = MyJmsResourceAdapter
        </Resource>
```
### Add to your web.xml or atmosphere.xml
```xml
    <description>Atmosphere Chat</description>
    <display-name>Atmosphere Chat</display-name>
    <servlet>
        <description>AtmosphereServlet</description>
        <servlet-name>AtmosphereServlet</servlet-name>
        <servlet-class>org.atmosphere.cpr.AtmosphereServlet</servlet-class>
        <!-- limit classpath scanning to speed up starting, not mandatory -->
        <init-param>
            <param-name>org.atmosphere.cpr.packages</param-name>
            <param-value>org.atmosphere.samples</param-value>
        </init-param>
        <init-param>
            <param-name>org.atmosphere.interceptor.HeartbeatInterceptor.clientHeartbeatFrequencyInSeconds</param-name>
            <param-value>10</param-value>
        </init-param>
**        <init-param>**
            **<param-name>org.atmosphere.plugin.jms.JMSBroadcaster.JNDINamespace</param-name>**
            **<param-value>java:comp/env/jms/</param-value>**
        **</init-param>**
        <load-on-startup>0</load-on-startup>
        <async-supported>true</async-supported>
    </servlet>
    <servlet-mapping>
        <servlet-name>AtmosphereServlet</servlet-name>
        <url-pattern>/chat/*</url-pattern>
    </servlet-mapping>
**    <resource-ref>**
        **<res-ref-name>jms/atmosphereFactory</res-ref-name>**
        **<res-type>javax.jms.ConnectionFactory</res-type>**
        **<res-auth>Container</res-auth>**
    **</resource-ref>**

    **<resource-ref>**
        **<res-ref-name>jms/atmosphere</res-ref-name>**
        **<res-type>javax.jms.Topic</res-type>**
        **<res-auth>Container</res-auth>**
    **</resource-ref>**
```
That's it!