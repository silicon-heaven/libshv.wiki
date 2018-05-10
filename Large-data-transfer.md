# Large data transfer, streaming, rsh, tunneling

## How to get large files like logs or video stream from devices?
### Tunnel creation
1. client1 should call RPC method like `tunnel` or something on remote client2 node, return value will be new tunnel handle. There is no special name for the method, every method which returns tunnel handle is considered to be tunnel creator
1. client2 will create new RPC connection to broker with its credentials (new connection will be client3 in rest of the text) and returns its mount point to client2. Client3 mount point will be part of returned tunnel handle.

### Writing to the tunnel
* client1 will call method `write` on tunnel shvPath with requestId == 0. Tunnel shPath is composed from client2 shvPath and the tunnel relative path returned in the tunnel handle.

### Reading the tunnel
* client3 sends RpcResponses with requestId same as one used for the tunnel creation. Client1 have to check responses requestId to pick up the tunnel ones.

### Closing tunnel
* client1 call method `close` on the tunnel shvPath
* client3 closes connection to broker
