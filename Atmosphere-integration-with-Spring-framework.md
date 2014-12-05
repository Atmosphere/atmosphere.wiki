To configure Atmosphere as a Spring bean follow these steps:

1. Define a Spring context:

``<beans xmlns="http://www.springframework.org/schema/beans"``
       ``xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"``
       ``xmlns:context="http://www.springframework.org/schema/context"``
       ``xsi:schemaLocation="http://www.springframework.org/schema/beans``
       ``http://www.springframework.org/schema/beans/spring-beans.xsd``
       ``http://www.springframework.org/schema/context``
       ``http://www.springframework.org/schema/context/spring-context-3.2.xsd">``

    ``<!-- Bean creation using appropriate constructor -->``
    ``<bean id="framework" class="org.atmosphere.cpr.AtmosphereFramework">``
        ``<constructor-arg index="0" value="false"/>``
        ``<constructor-arg index="1" value="false"/>``
    ``</bean>``

    ``<!-- Configure Atmosphere framework -->``
    ``<bean class="org.springframework.beans.factory.config.MethodInvokingFactoryBean">``
        ``<property name="targetObject" ref ="framework"/>``
        ``<property name="targetMethod" value="init"/>``
        ``<property name="arguments">``
            ``<list>``
                ``<bean class="ru.sbrf.clt.web.server.AtmosphereServletConfig">``
                    ``<property name="config">``
                        ``<map>``
                            ``<entry key="org.atmosphere.cpr.broadcasterClass" value="org.atmosphere.cpr.DefaultBroadcaster"/>``
                            ``<entry key="org.atmosphere.cpr.AtmosphereInterceptor"``
                                   ``value="org.atmosphere.gwt20.server.GwtRpcInterceptor,``
                                          ``org.atmosphere.interceptor.AtmosphereResourceStateRecovery"``
                            ``/>``
                            ``<entry key="org.atmosphere.cpr.AnnotationProcessor" value="ru.sbrf.clt.web.server.NullAnnotationProcessor"/>``
                            ``<entry key="org.atmosphere.cpr.broadcaster.shareableThreadPool" value="true"/>``
                            ``<entry key="org.atmosphere.cpr.broadcaster.maxProcessingThreads" value="20"/>``
                            ``<entry key="org.atmosphere.cpr.broadcaster.maxAsyncWriteThreads" value="20"/>``
                            ``<entry key="org.atmosphere.cpr.broadcasterLifeCyclePolicy" value="IDLE_DESTROY"/>``
                        ``</map>``
                    ``</property>``
                ``</bean>``
                ``<value>false</value>``
            ``</list>``
        ``</property>``
    ``</bean>``

    ``<!-- Add an Atomsphere handler (if necessary) -->``
    ``<bean class="org.springframework.beans.factory.config.MethodInvokingFactoryBean">``
        ``<property name="targetObject" ref ="framework"/>``
        ``<property name="targetMethod" value="addAtmosphereHandler"/>``
        ``<property name="arguments">``
            ``<list>``
                ``<value>/NewDesign/atmosphere/rpc</value>``
                ``<bean class="ru.sbrf.clt.web.server.GwtRpcAtmosphereHandler"/>``
            ``</list>``
        ``</property>``
    ``</bean>``

    `<!-- Add an Atomsphere listener (if necessary) -->`
    `<bean class="org.springframework.beans.factory.config.MethodInvokingFactoryBean">`
        `<property name="targetObject" ref ="framework"/>`
        `<property name="targetMethod" value="addBroadcasterListener"/>`
        `<property name="arguments">`
            `<list>`
                `<bean class="ru.sbrf.clt.web.server.JGroupsBroadcasterListener"/>`
            `</list>`
        `</property>`
    `</bean>`

`</beans>`

Context uses fake class that implements ServletConfig:

`public class AtmosphereServletConfig implements ServletConfig {`

    `private Map<String, String> config;`

    `@Override`
    `public String getServletName() {`
        `return "AtmosphereFramework";`
    `}`

    `@Override`
    `public ServletContext getServletContext() {`
        `return (ServletContext) Proxy.newProxyInstance(getClass().getClassLoader(), new Class[]{ServletContext.class},`
                `new InvocationHandler() {`
                    `@Override`
                    `public Object invoke(Object proxy, Method method, Object[] args) throws Throwable {`
                        `return ServletProxyFactory.getDefault().proxy(proxy, method, args);`
                    `}`
                `}`
        `);`
    `}`

    `@Override`
    `public String getInitParameter(String s) {`
        `return config.get(s);`
    `}`

    `@Override`
    `public Enumeration<String> getInitParameterNames() {`
        `return Collections.enumeration(config.values());`
    `}`

    `public Map<String, String> getConfig() {`
        `return config;`
    `}`

    `public void setConfig(Map<String, String> config) {`
        `this.config = config;`
    `}`

`}`

2. Define simple servlet:
`public class AtmosphereServlet extends HttpServlet {`

    `private static final long serialVersionUID = 6755906261738522768L;`

    `@Autowired`
    `private AtmosphereFramework framework;`

    `@Override`
    `public void init(ServletConfig config) throws ServletException {`
        `super.init(config);`

        `WebApplicationContextUtils.`
                `getRequiredWebApplicationContext(getServletContext()).`
                `getAutowireCapableBeanFactory().`
                `autowireBean(this);`
    `}`

    `@Override public void doHead(HttpServletRequest req, HttpServletResponse res) throws IOException, ServletException { doPost(req, res); }`
    `@Override public void doOptions(HttpServletRequest req, HttpServletResponse res) throws IOException, ServletException { doPost(req, res); }`
    `@Override public void doTrace(HttpServletRequest req, HttpServletResponse res) throws IOException, ServletException { doPost(req, res); }`
    `@Override public void doDelete(HttpServletRequest req, HttpServletResponse res) throws IOException, ServletException { doPost(req, res); }`
    `@Override public void doPut(HttpServletRequest req, HttpServletResponse res) throws IOException, ServletException { doPost(req, res); }`
    `@Override public void doGet(HttpServletRequest req, HttpServletResponse res) throws IOException, ServletException { doPost(req, res); }`

    `@Override`
    `public void doPost(HttpServletRequest req, HttpServletResponse res)`
            `throws IOException, ServletException {`
        `framework.doCometSupport(AtmosphereRequest.wrap(req), AtmosphereResponse.wrap(res));`
    `}`

`}`

It's almost as a standard Atmosphere servlet, but framework is autowired from Spring.

3. Define servlet in web.xml with no configuration:
    `<servlet>`
        `<servlet-name>AtmosphereServlet</servlet-name>`
        `<servlet-class>ru.sbrf.clt.web.server.AtmosphereServlet</servlet-class>`
        `<async-supported>true</async-supported>`
    `</servlet>`
    `<servlet-mapping>`
        `<servlet-name>AtmosphereServlet</servlet-name>`
        `<url-pattern>/NewDesign/atmosphere/*</url-pattern>`
    `</servlet-mapping>`

