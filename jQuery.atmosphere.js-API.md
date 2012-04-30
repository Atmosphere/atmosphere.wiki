The jQuery.atmosphere.js client supports maybe features. This document describes all the features and how to use it.

### jQuery.atmopshere
The first steps when writing client side application with Atmosphere is to get a reference to the main Atmosphere's client object

```javascript
var socket = $.atmosphere() 
```

### jQuery.atmopshere.AtmosphereRequest
The next step is to create the request object that will be used to subscribe (or connect) to the Atmosphere's server side component. The AtmosphereRequest object is defined as:

```javascript
var request = new $.atmosphere.AtmosphereRequest();
request.**{options}**
```
or 
```javascript
var request = **{options}**
```
### Available Options
#### url [default = '']
The URL to connect. URL must always starts with _http://_ or _https://_
#### timeout [default = 300000]
The maximum time a connection stay opened when no message (or event) are sent or received.
#### method [default = 'GET']
The HTTP method to use.
#### headers [default = {}]
A list of headers to send
#### contentType [default = '']
The request's content-type
#### callback [default = null] 
A function that will be invoked during the life cycle of a request. The response's function callback is defined as:
```javascript
 function(jQuery.atmosphere.AtmosphereRequest.Response) {
 }
```
The callback will be invoked every time the request's life cycle events. See jQuery.atmosphere.AtmosphereRequest.response.state for a list of life cycle events. It is recommended to use the specific function's callback instead of this request's options: see request.onOpen, request.onClose, request.onMessage etc. for more details.
#### url [default = ''] 
The request URL
#### data [default = ''] 
The request body (required when doing a POST or PUT)
#### suspend [default = 'true'] 
Suspend the request, always reconnect if the connection gets closed (for whatever reason), independently of the transport used.
#### maxRequest [default = '60'] 
The maximum number of requests that will be executed. Once the maximum gets reached, the connection will be closed.
#### maxStreamingLength [default = '10000000'] 
When the streaming transport is used, the maximum size of the body received. Once reached the connection will be closed and re-opened
#### logLevel [default = 'info'] 
The log level. Value allowed are 'info', 'debug' and 'error'
#### transport [default = 'long-polling'] 
The transport Atmosphere will use between the client and server. Allowed value are **long-polling**, **streaming**, **jsonp**, **sse** and **websocket**
#### fallbackTransport [default = 'streaming'] 
If either the client or server isn't able to support the selected 'transport', the fallback value will be used. Allowed value are **long-polling**, **streaming**, **jsonp**, **sse** and **websocket**
#### fallbackMethod [default = 'GET']
Used when the fallbackTransport gets used.
#### webSocketImpl [default = null]
The WebSocket API to use. As an example, you can use [Flash WebSocket](https://github.com/gimite/web-socket-js)
#### webSocketUrl [default = null]
The webSocketUrl appended to the request.data when defined. This is useful if the Atmosphere Server Side Component is using a custom implementation of [WebSocketProtocol](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/websocket/WebSocketProtocol.html) implementation and will be appended to WebSocket messages send to the server. The message will looks like:
```javascript
request.data = request.webSocketPathDelimiter + _request.webSocketUrl + request.webSocketPathDelimiter + request.data;
```
#### webSocketPathDelimiter [default = '@@]
The token delimiter used to wrap request.data when websockets messages are sent. This value is used with the webSocketUrl attribute.
#### enableXDR [default = 'false']
Enable CORS (Cross Origin Resource Charing)[http://en.wikipedia.org/wiki/Cross-origin_resource_sharing] 
#### rewriteURL [default = 'false']
When enableXDR is set to true, the rewriteURL will be used to decide if the JSESSION_ID cookie be send to the remote server. 
#### attachHeadersAsQueryString [default = 'true']
Pass all headers as query string. Some browser only support the GET method with some transport and prevent setting headers. As an example, the WebSocket API doesn't allow setting headers, and instead the headers will be passed as a query string. See this [class](http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/cpr/HeaderConfig.html) for the list of supported headers.
#### executeCallbackBeforeReconnect [default = 'false']
Execute the request's callback before or after reconnecting again to the server.
#### withCredentials [default = 'false']
True when user credentials are to be included in a cross-origin request. False when they are to be excluded in a cross-origin request and when cookies are to be ignored in its response. 
#### trackMessageLength [default = 'false']
Track the size of the received request. This attribute must be used with the help of the Atmosphere's Server Side components called TrackMessageSizeFilter(http://atmosphere.github.com/atmosphere/apidocs/org/atmosphere/client/TrackMessageSizeFilter.html). When used, the server will use the following protocol when sending messages back to the client
```
    <message-length> <message-delimiter> message <message-delimiter> 
```
This attribute is useful when your server side component send large chunked message. Using the trackMessageLength, the client will make sure the message has been fully received before invoking the callback. If not set, the callback might be invoked with partial message.



