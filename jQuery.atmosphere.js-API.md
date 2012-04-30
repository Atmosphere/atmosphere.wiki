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
 function(jQuery.atmosphere.AtmosphereRequest.response) {
 }
```
The callback will be invoked every time the request's life cycle events. See jQuery.atmosphere.AtmosphereRequest.response.state for a list of life cycle events. It is recommended to use the specific function's callback instead of this request's options: see request.onOpen, request.onClose, request.onMessage etc. for more details.



