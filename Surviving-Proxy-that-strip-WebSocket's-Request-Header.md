Some proxy strips the "Upgrade: websocket" header when proxing the request, making an Atmosphere application unstable with unpredicted result. Two solutions:
* First, just set client side a query string in the form of:
```js
   request.headers = {"Connection": "Upgrade", "Upgrade": "websocket"}
```
With Atmosphere 2.1 and Up, just do
```js
  request.headers = {"X-Atmosphere-WebSocket-Proxy": "true"}
```