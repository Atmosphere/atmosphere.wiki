# Configururing Atmosphere as a Spring bean

##1. Define a Spring context:

```xml
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:context="http://www.springframework.org/schema/context"
       xsi:schemaLocation="http://www.springframework.org/schema/beans
       http://www.springframework.org/schema/beans/spring-beans.xsd
       http://www.springframework.org/schema/context
       http://www.springframework.org/schema/context/spring-context-3.2.xsd">

    <!-- Bean creation using appropriate constructor -->
    <bean id="framework" class="org.atmosphere.cpr.AtmosphereFramework">
        <constructor-arg index="0" value="false"/>
        <constructor-arg index="1" value="false"/>
    </bean>

    <!-- Configure Atmosphere framework -->
    <bean class="org.springframework.beans.factory.config.MethodInvokingFactoryBean">
        <property name="targetObject" ref ="framework"/>
        <property name="targetMethod" value="init"/>
        <property name="arguments">
            <list>
                <bean class="ru.sbrf.clt.web.server.AtmosphereServletConfig">
                    <property name="config">
                        <map>
                            <entry key="org.atmosphere.cpr.broadcasterClass" value="org.atmosphere.cpr.DefaultBroadcaster"/>
                            <entry key="org.atmosphere.cpr.AtmosphereInterceptor" value="__LIST_OF_ATMOSPHEREINTERCEPTOR__"/>
                            <!-- If you don't want Atmosphere to scan for annotation -->
                            <entry key="org.atmosphere.cpr.AnnotationProcessor" value="org.atmosphere.util.VoidAnnotationProcessor"/>
                             <!-- Add you Atmosphere's Properties here. See @org.atmosphere.cpr.AtmosphereConfig -->
                            <entry key="org.atmosphere.cpr.broadcasterLifeCyclePolicy" value="IDLE_DESTROY"/>
                        </map>
                    </property>
                </bean>
                <value>false</value>
            </list>
        </property>
    </bean>

    <!-- Add an Atomsphere handler (if necessary) -->
    <bean class="org.springframework.beans.factory.config.MethodInvokingFactoryBean">
        <property name="targetObject" ref ="framework"/>
        <property name="targetMethod" value="addAtmosphereHandler"/>
        <property name="arguments">
            <list>
                <value>__PATH__</value>
                <bean class="__YOUR_ATMOSPHERE_HANDLER__"/>
            </list>
        </property>
    </bean>

    <!-- Add an Atomsphere listener (if necessary) -->
    <bean class="org.springframework.beans.factory.config.MethodInvokingFactoryBean">
        <property name="targetObject" ref ="framework"/>
        <property name="targetMethod" value="addBroadcasterListener"/>
        <property name="arguments">
            <list>
                <bean class="__YOUR_ATMOSPHERE_HANDLER__"/>
            </list>
        </property>
    </bean>

</beans>
```
Context uses fake class that implements ServletConfig:
```java
public class AtmosphereServletConfig implements ServletConfig {

    private Map<String, String> config;

    @Override
    public String getServletName() {
        return "AtmosphereFramework";
    }

    @Override
    public ServletContext getServletContext() {
        return (ServletContext) Proxy.newProxyInstance(getClass().getClassLoader(), new Class[]{ServletContext.class},
                new InvocationHandler() {
                    @Override
                    public Object invoke(Object proxy, Method method, Object[] args) throws Throwable {
                        return ServletProxyFactory.getDefault().proxy(proxy, method, args);
                    }
                }
        );
    }

    @Override
    public String getInitParameter(String s) {
        return config.get(s);
    }

    @Override
    public Enumeration<String> getInitParameterNames() {
        return Collections.enumeration(config.values());
    }

    public Map<String, String> getConfig() {
        return config;
    }

    public void setConfig(Map<String, String> config) {
        this.config = config;
    }

}
```
## 2. Define simple servlet:
```java
public class AtmosphereServlet extends HttpServlet {

    private static final long serialVersionUID = 6755906261738522768L;

    @Autowired
    private AtmosphereFramework framework;

    @Override
    public void init(ServletConfig config) throws ServletException {
        super.init(config);

        WebApplicationContextUtils.
                getRequiredWebApplicationContext(getServletContext()).
                getAutowireCapableBeanFactory().
                autowireBean(this);
    }

    @Override public void doHead(HttpServletRequest req, HttpServletResponse res) throws IOException, ServletException { doPost(req, res); }
    @Override public void doOptions(HttpServletRequest req, HttpServletResponse res) throws IOException, ServletException { doPost(req, res); }
    @Override public void doTrace(HttpServletRequest req, HttpServletResponse res) throws IOException, ServletException { doPost(req, res); }
    @Override public void doDelete(HttpServletRequest req, HttpServletResponse res) throws IOException, ServletException { doPost(req, res); }
    @Override public void doPut(HttpServletRequest req, HttpServletResponse res) throws IOException, ServletException { doPost(req, res); }
    @Override public void doGet(HttpServletRequest req, HttpServletResponse res) throws IOException, ServletException { doPost(req, res); }

    @Override
    public void doPost(HttpServletRequest req, HttpServletResponse res)
            throws IOException, ServletException {
        framework.doCometSupport(AtmosphereRequest.wrap(req), AtmosphereResponse.wrap(res));
    }

}
```
It's almost as a standard Atmosphere servlet, but framework is autowired from Spring.

## 3. Define servlet in web.xml with no configuration:
```xml
    <servlet>
        <servlet-name>AtmosphereServlet</servlet-name>
        <servlet-class>__YOUR_ATMOSPHERE_SERVLET__</servlet-class>
        <async-supported>true</async-supported>
    </servlet>
    <servlet-mapping>
        <servlet-name>AtmosphereServlet</servlet-name>
        <url-pattern>__PATH__</url-pattern>
    </servlet-mapping>
```

That's all.