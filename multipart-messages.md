# Multipart messages

New meta key `part` will be introduced in RpcResponse.

`part` can have following values:
1. `[n,m]` - part `n` of `m` message parts
1. `[n]` - part `n` of unknown number of message parts
1. `[null]` - unknown part of unknown number of message parts
1. `[m,m]` or part key is missing - last message part
 
Receiver of multipart message can cancel whole transfer, if it sent back Error RpcResponse, `rcid` must be part of RpcRequest to enable this.

What multipart messages can be good for:
* transfer big file in N chunks with progress
* keep client informed about progress of very long time lasting Rpc Call