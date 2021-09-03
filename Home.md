## PWng Application API (PWAA)

Planeworld Next Generation uses JSON-RPC 2.0 for communication via websocket. For details of the JSON-RPC communication protocol, have a look at
* a general description: [JSON-RPC Wikipedia](https://de.wikipedia.org/wiki/JSON-RPC)
* the specification: [JSON-RPC 2.0 Specification](http://www.simple-is-better.org/json-rpc/jsonrpc20.html)

### Server-Client Relationship
For this section it is important to distinguish PWng Application API (PWAA) from JSON-RPC communication protocol when it comes to server-client definitions
1. The PwNG application server will be called pwng-server in the following, the client will be called pwng-client accordingly.
2. The JSON-RPC 2.0 server will be called j-server in the following, the client will be called j-client accordingly.

JSON-RPC 2.0 is a server-client based protocol. In general, pwng-server will answer request from the client, but there are also cases, where pwng-server might have a request for the client. Therefore, pwng-server and pwng-client may both act as j-server and j-client.

### Subscriptions and Commands
There are two different types of pwng-client-side JSON-RPC-requests, commands and subscriptions. Commands are single JSON-RPC-requests, that will lead to an answer (JSON-RPC-result/-error) from pwng-server. Subscriptions will also get a response, signaling if subscription succeeded, but trigger frequent updates from pwng-server. These updates are sent as JSON-RPC-notifications.

Commands always start with the prefix _cmd__ while subscriptions are prefixed by _sub__ / _unsub__.

#### Commands
For now, there are three commands:
* cmd_start_simulation
* cmd_stop_simulation
* cmd_shutdown

#### Subscriptions
Subscription topics are
* prefixed with _sub__ and _unsub__
* suffixed with update frequency, which is
  * _f0:  every server update
  * _f01: each 0.1s
  * _f05: each 0.5s
  * _f1:  each 1s
  * _f5:  each 5s
  * _f10: each 10s

Suffixes will be implemented and description of subscription topics will be described soon.

## Galaxy Examples