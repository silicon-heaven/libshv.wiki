# Large data transfer, streaming, rsh, tunneling

## Tunneling?
### Tunnel creation
1. client1 should call RPC method like `tunnel` or something on remote client2 node, return value will be new tunnel handle. There is no special name for the method, every method which returns tunnel handle is considered to be tunnel creator

### Writing to the tunnel
* client1 send RpcResponse with requestId and clientIds from `TunnelHandle` returned when tunnel was created.
* when client2 receives RpcResponse with requestId from the `TunnelHandle`, then it considers response to be tunneled data
* the same requestId is used by client1 for every chunk of data written to the tunnel

### Reading from the tunnel
* client2 send RpcResponse with requestId and clientIds from create tunnel RPC call.
* when client1 receives RpcResponse with requestId from the create tunnel RPC call, then it considers response to be tunneled data
* the same requestId is used by client2 for every chunk of data written to the tunnel

### Closing tunnel
* WIP

### tunnels with dedicated connection
Sometimes it is convenient to create dedicated RPC connection for tunnel.
