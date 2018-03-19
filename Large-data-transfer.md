# Large data transfer, streaming, rsh

## How to get large files like logs or video stream from devices?

1. client1 should call RPC method like `tunnel` or something on remote client2 node, return value will be new tunnel handle
1. client2 will create new RPC connection to broker with ID/credentials from `tunnel` command params
1. client1 will create new RPC connection to broker with tunnel handle
1. client2 will send data available to client1 through tunnel using RpcNotify
1. client1 will send data to client2 through tunnel using RpcNotify
1. when no more data is available on client2 side, then it closes connection to destroy tunnel
1. when client1 wants to destroy tunnel, then it simply closes its connection


## OBSOLETE client message is too large

1. open slave socket (knock-knock with clientId of master socket)
1. send message
1. wait for the response in case of RpcRequest
1. close slave socket

## server message is too large

1. request slave-socket, RPC call method: "createSlaveSocket"
1. wait for client knock-knock message
1. send message to slave socket
1. wait for the response in case of RpcRequest
1. close slave socket

