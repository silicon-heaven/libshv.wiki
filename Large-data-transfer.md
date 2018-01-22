# Large data transfer

## client message is too large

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

