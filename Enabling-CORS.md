In order to use [Cross-Origin resource sharing](http://en.wikipedia.org/wiki/Cross-origin_resource_sharing) (CORS), you can either use the Filter that ships with your WebServer, or write a simple one like:
```java
public class CorsFilter implements Filter{
    @Override
    public void doFilter(ServletRequest request, ServletResponse response, FilterChain chain) 
            throws IOException, ServletException {      
        HttpServletRequest req = (HttpServletRequest)request;                                   
        HttpServletResponse res = (HttpServletResponse)response;  

        if(req.getHeader("Origin") != null){
            res.addHeader("Access-Control-Allow-Origin", "*");
        }

        if("OPTIONS".equals(req.getMethod())){
            res.addHeader("Access-Control-Allow-Methods", "OPTIONS, GET, POST");
            res.addHeader("Access-Control-Expose-Headers", "
              X-Cache-Date, X-Atmosphere-tracking-id");
            res.addHeader("Access-Control-Allow-Headers",
                    "Origin, Content-Type, X-Atmosphere-Framework, 
                     X-Cache-Date, X-Atmosphere-tracking-id, X-Atmosphere-Transport");
            res.addHeader("Access-Control-Max-Age", "-1");
        }                                              
        chain.doFilter(req, res);
    }

    @Override
    public void destroy() { }
   
    @Override
    public void init(FilterConfig filterConfig) throws ServletException { }   
} 
```
On atmosphere.js side, make sure you configure the enableXDR to true:
```js
  AtmosphereRequest request = new $.atmosphere.AtmosphereRequest();
  request.enableXDR = true;
  request.readResponseHeaders = false;
```
Search the [mailing list](https://groups.google.com/group/atmosphere-framework?pli=1) as well for proxies information.