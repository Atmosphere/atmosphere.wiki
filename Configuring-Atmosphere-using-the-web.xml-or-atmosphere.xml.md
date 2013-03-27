The following elements can be utilized to configure your Atmosphere's application via your web.xml or your atmosphere.xml. 

## web.xml
```xml
    <init-param>
      <param-name>NAME</param-name>
      <param-value>VALUE</param-value>
    </init-param>
```
## atmosphere.xml
```xml
     <applicationConfig>
        <param-name>NAME</param-name>
        <param-value>VALUE</param-value>
     </applicationConfig>
```
See [this](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/cpr/ApplicationConfig.html) page for a list of properties.