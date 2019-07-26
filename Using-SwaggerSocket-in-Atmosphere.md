The Atmosphere Framework includes [SimpleRestInterceptor] (http://async-io.org/apidocs/org/atmosphere/interceptor/SimpleRestInterceptor.html) which enables the existing REST services to be transparently invoked over Websocket. 

### Default data binding
This binding describes how REST requests and responses are represented in Websocket messages. 
It is originated from [SwaggerSocket](https://github.com/wordnik/swaggersocket) and has been simplified and enhanced from its initial version.

This binding has the following characteristics.
* Each request contains the method, path, and optional type and data.

* Each request may be sent with a unique-ID for the client to correlate responses to its requests.

* The content-type header can be optionally supplied if the content is present.

* The accept header can be optionally supplied if the response is expected.

* Arbitrary Http headers are supported, but they may be omitted if thet are not part of the application semantics.

* The content entity can be optionally supplied following the envelope.

* A large message can be transported as a series of messages that can be reassembled at the receiving end.

* The server can periodically send a heartbeat message to the connected clients to keep the connections alive.

The following message format is used for this binding. Each message is represented as a text or binary Websocket message. It consists of the headers part encoded in json and the optional content part which follows the headers part.

#### Format: General Syntax

{"id": "_identifier_", "code": _status_code_, "method": "_method_", "path": "_path_", "type": "_type_value_", "accept": "_accept_value_", "headers": _headers_map_, "continue": _continue_} _content_

where

* _identifier_ represents an identifier for the request message which is used in any response message to refer to the original request message,

* _status_code_ represents the status code of the response message.

* _method_ represents the request method,

* _path_ represents the request path,

* _type_ and accept represent the optional content-type and accept header values.

* _headers_map_ represents the optional headers other than content-type and accept headers.

* _content_ represents the optional content entity.

* _continue_ represents the optional boolean value which indicates the message continues, in other words, followed by another message.

### Samples
Atmosphere's [samples](https://github.com/Atmosphere/atmosphere-samples) include [cxf-greeter-swaggersocket](http://search.maven.org/#search%7Cgav%7C1%7Cg%3A%22org.atmosphere.samples%22%20AND%20a%3A%22atmosphere-cxf-greeter-swaggersocket%22). This sample demonstrates how this interceptor is used to enable [DefaultApi](https://github.com/Atmosphere/atmosphere-samples/blob/master/samples/cxf-greeter-swaggersocket/src/main/java/org/atmosphere/samples/greeter/cxf/api/DefaultApi.java) to support SwaggerSocket. Some operations perform plain request-response operations, and some utilize an underlining WebSocket connection to publish and deliver responses asynchronous.
