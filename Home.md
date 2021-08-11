## PWng Application API (PWAA)

Planeworld Next Generation uses JSON-RPC 2.0 for communication via websocket. For details of the JSON-RPC communication protocol, have a look at
* a general description: [JSON-RPC Wikipedia](https://de.wikipedia.org/wiki/JSON-RPC)
* the specification: [JSON-RPC 2.0 Specification](http://www.simple-is-better.org/json-rpc/jsonrpc20.html)

### Server-Client Relationship
For this section it is important to distinguish PWng Application API (PWAA) from JSON-RPC communication protocol when it comes to server-client definitions
1. The PwNG application server will be called pwng-server in the following, the client will be called pwng-client accordingly.
2. The JSON-RPC 2.0 server will be called j-server in the following, the client will be called j-client accordingly.

JSON-RPC 2.0 is a server-client based protocol. In general, pwng-server will answer request from the client, but there are also cases, where pwng-server might have a request for the client. Therefore, pwng-server and pwng-client may both act as j-server and j-client.

### Subscription
Subscription topics are
* prefixed with _sub__ and _unsub__, respectively
* suffixed with update frequency, which is
  * _f0:  inf Hz
  * _f01: 0.1 Hz
  * _f05: 0.5 Hz
  * _f1:  1.0 Hz
  * _f5:  5.0 Hz
  * _f10: 10.0 Hz





