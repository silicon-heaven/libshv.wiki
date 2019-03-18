# Large data transfer, streaming, rsh, tunneling

## Tunneling

TunnelCtl::State
1. FindTunnelRequest
2. FindTunnelResponse
3. CreateTunnelRequest
4. CreateTunnelResponse
5. CloseTunnel

* client 1: shvagent
* client 2: shvrsh
* client 3: shvrexec

`shvagent` login
```
1 <== <T:RpcMessage,id:1,method:"hello">i{}                                                                                                       
1 ==> <T:RpcMessage,id:1>i{result:{"nonce":"1437608631"}}                                                                                         
1 <== <T:RpcMessage,id:2,method:"login">i{params:{"login":{"password":"73f422e5fb395a0ad8af042402e835b73d9218a7","type":"SHA1","user":"iot"},"opti ons":{"device":{"mountPoint":"test/agent"},"idleWatchDogTimeOut":180}}}
1 ==> <T:RpcMessage,id:2>i{result:{"clientId":1}}
```
`shvrsh` login
```                                                                                                 
2 <== <T:RpcMessage,id:1,method:"hello">i{}                                                                                                       
2 ==> <T:RpcMessage,id:1>i{result:{"nonce":"1336980497"}}                                                                                         
2 <== <T:RpcMessage,id:2,method:"login">i{params:{"login":{"password":"d622fa9568f5dda56ea22bd25526b4c7b778e13d","type":"SHA1","user":"iot"},"opti ons":{"idleWatchDogTimeOut":0}}}
2 ==> <T:RpcMessage,id:2>i{result:{"clientId":2}}
```
`shvrsh` calls method `runPtyCmd` on `shvagent` to create tunnel 
```
2 <== <T:RpcMessage,id:3,shvPath:"test/agent",method:"launchRexec">i{params:{"method":"runPtyCmd","params":["/bin/bash",123,34]}}
1 ==> <T:RpcMessage,id:3,shvPath:"",method:"launchRexec",cid:2,protocol:1u,grant:"rd">i{params:{"method":"runPtyCmd","params":["/bin/bash",123,34]}}
```
`shvagent` asks shvbroker to find node with public IP to open tunnel, there might be more brokers in broker tree and the `TunnelCtl::State::FindTunnelRequest` tries to find one with public IP closest to client opening tunnel.
```
1 <== <T:RpcMessage,id:3,cid:2,rcid:null,tctl:<T:TunnelCtl>i{State:1}>i{}
```
`shvbroker` response with tunneling broker IP and secret to login, this is the same broker in this case. Note `TunnelCtl::State::FindTunnelResponse`
```
1 ==> <T:RpcMessage,id:3,tctl:<T:TunnelCtl>i{State:2,Host:"10.0.3.93",Port:3755,Secret:"ef9b3cd47426dfbfb295a63df5e0e8bf57ffafae",CallerIds:2}>i{}
```
`shvrexec` logins to broker with secret to create tunnel
```
3 <== <T:RpcMessage,id:1,method:"hello">i{}
3 ==> <T:RpcMessage,id:1>i{result:{"nonce":"1524437174"}}
3 <== <T:RpcMessage,id:2,method:"login">i{params:{"login":{"password":"6299fa3137d1615cbc93a7de35edd3b6de0bfaea","type":"SHA1","user":""},"options":{"idleWatchDogTimeOut":0,"tunnel":{"secret":"ef9b3cd47426dfbfb295a63df5e0e8bf57ffafae"}}}}
3 ==> <T:RpcMessage,id:2>i{result:{"clientId":3}}
```
`shvrexec` opens tunnel like response to `request id 3` (previous method call `runPtyCmd`), response contains tunneling broker public IP and also the secret to login. Note `rcid` field, this enables to make response to this response. Note `TunnelCtl::State::CreateTunnelRequest`
```
3 <== <T:RpcMessage,id:3,cid:2,rcid:null,tctl:<T:TunnelCtl>i{State:3,Host:"10.0.3.93",Port:3755,Secret:"ef9b3cd47426dfbfb295a63df5e0e8bf57ffafae",RequestId:3,CallerIds:2}>i{}
2 ==> <T:RpcMessage,id:3,protocol:1u,rcid:3,tctl:<T:TunnelCtl>i{State:3,Host:"10.0.3.93",Port:3755,Secret:"ef9b3cd47426dfbfb295a63df5e0e8bf57ffafae",RequestId:3,CallerIds:2}>i{}
```
`shvrsh` answers with `TunnelCtl::State::CreateTunnelResponse` and `rcid` field to record client ids for response to this response
```
2 <== <T:RpcMessage,id:3,cid:3,rcid:null,tctl:<T:TunnelCtl>i{State:4}>i{}
3 ==> <T:RpcMessage,id:3,protocol:1u,rcid:2,tctl:<T:TunnelCtl>i{State:4}>i{}
```
the tunnel is created now

`shvrsh` and `shvrexec` are writing to the tunnel as responses with `rq id == 3`
```
3 <== <T:RpcMessage,id:3,cid:2>i{result:[1,"fanda@tecka:~/proj/_build/shv/bin$ "]}
2 ==> <T:RpcMessage,id:3,protocol:1u>i{result:[1,"fanda@tecka:~/proj/_build/shv/bin$ "]}
2 <== <T:RpcMessage,id:3,cid:3>i{result:[0,"l"]}
3 ==> <T:RpcMessage,id:3,protocol:1u>i{result:[0,"l"]}
3 <== <T:RpcMessage,id:3,cid:2>i{result:[1,"l"]}
2 ==> <T:RpcMessage,id:3,protocol:1u>i{result:[1,"l"]}
2 <== <T:RpcMessage,id:3,cid:3>i{result:[0,"s"]}
3 ==> <T:RpcMessage,id:3,protocol:1u>i{result:[0,"s"]}
3 <== <T:RpcMessage,id:3,cid:2>i{result:[1,"s"]}
2 ==> <T:RpcMessage,id:3,protocol:1u>i{result:[1,"s"]}
2 <== <T:RpcMessage,id:3,cid:3>i{result:[0,"\r"]}
3 ==> <T:RpcMessage,id:3,protocol:1u>i{result:[0,"\r"]}
3 <== <T:RpcMessage,id:3,cid:2>i{result:[1,"\r\n"]}
2 ==> <T:RpcMessage,id:3,protocol:1u>i{result:[1,"\r\n"]}
3 <== <T:RpcMessage,id:3,cid:2>" ... 362 bytes of data ... "
2 ==> <T:RpcMessage,id:3,protocol:1u>" ... 362 bytes of data ... "
3 <== <T:RpcMessage,id:3,cid:2>" ... 766 bytes of data ... "
2 ==> <T:RpcMessage,id:3,protocol:1u>" ... 766 bytes of data ... "
3 <== <T:RpcMessage,id:3,cid:2>i{result:[1,"fanda@tecka:~/proj/_build/shv/bin$ "]}
2 ==> <T:RpcMessage,id:3,protocol:1u>i{result:[1,"fanda@tecka:~/proj/_build/shv/bin$ "]}
```
### Tunnel creation
1. client1 should call RPC method like `tunnel` or something on remote client2 node, return value will be new tunnel handle. There is no special name for the method, every method which sends `revCallerIds` in response meta data and `revRequestId` inr result is considered to be tunnel creator

### Writing to the tunnel
* client1 send fake RpcResponse with `revRequestId` and `revClientIds` returned when tunnel was created.
* when client2 receives fake RpcResponse, then it checks if `requestId == revRequestId` sent to client1
* the same fake RpcResponse is used by client1 for every chunk of data written to the tunnel

### Reading from the tunnel
* client2 send again RpcResponse with requestId and clientIds from create tunnel RPC call request.
* when client1 receives RpcResponse with requestId from the create tunnel RPC call, then it considers response to be tunneled data
* the same requestId is used by client2 for every chunk of data written to the tunnel

### Tunneled data
* All the tunneled data is transferred as RpcResponse with result set to list `[channel_no, payload]`
* every different result is invalid, possibly can be used to close tunnel 

### Closing tunnel
* WIP

### tunnels with dedicated connection
Sometimes it is convenient to create dedicated RPC connection for tunnel. See `shvrexec` application.

### Example session

All the messages are logged as they went through shvbroker like `client7=>broker=>client8` or `client8=>broker=>client7`

* client7 opens tunnel calling RPC method `runPtyCmd`
* client8 resposes with `revRequestId == 3` stored in the RPC request result. Reverse caller ids is set to 8, since fake RpcRecponse used to write to tunnel should be sent to the client8
```
<== client:7 <T:RpcMessage, id:5u, shvPath:".broker/clients/8/app", method:"runPtyCmd">i{params:["/bin/sh", 278, 92]}
==> client:8 <T:RpcMessage, id:5u, shvPath:"", method:"runPtyCmd", cid:7u>i{params:["/bin/sh", 278, 92]}
<== client:8 <T:RpcMessage, id:5u, cid:7u, rcid:null>i{result:3u}
==> client:7 <T:RpcMessage, id:5u, rcid:8u>i{result:3u}
```
* client8 writes launched process stdout ("$ sh: turning off NDELAY mode\r\n") to tunnel channel 1
```
<== client:8 <T:RpcMessage, id:5u, cid:7u>i{result:[1, b"$ sh: turning off NDELAY mode\r\n"]}
==> client:7 <T:RpcMessage, id:5u>i{result:[1, b"$ sh: turning off NDELAY mode\r\n"]}
```
* client 7 write "ls\r\n" to the tunnel with terminal echo tunneled back
```
<== client:7 <T:RpcMessage, id:3u, cid:8u>i{result:[0, b"l"]}
==> client:8 <T:RpcMessage, id:3u>i{result:[0, b"l"]}
<== client:8 <T:RpcMessage, id:5u, cid:7u>i{result:[1, b"l"]}
==> client:7 <T:RpcMessage, id:5u>i{result:[1, b"l"]}
<== client:7 <T:RpcMessage, id:3u, cid:8u>i{result:[0, b"s"]}
==> client:8 <T:RpcMessage, id:3u>i{result:[0, b"s"]}
<== client:8 <T:RpcMessage, id:5u, cid:7u>i{result:[1, b"s"]}
==> client:7 <T:RpcMessage, id:5u>i{result:[1, b"s"]}
<== client:7 <T:RpcMessage, id:3u, cid:8u>i{result:[0, b"\r"]}
==> client:8 <T:RpcMessage, id:3u>i{result:[0, b"\r"]}
<== client:8 <T:RpcMessage, id:5u, cid:7u>i{result:[1, b"\r\n"]}
==> client:7 <T:RpcMessage, id:5u>i{result:[1, b"\r\n"]}
```
* client8 writes `ls` command result to tunnel
```
<== client:8 <T:RpcMessage, id:5u, cid:7u>i{result:[1, b"bfsview        cp2cp\t    revitestdevice\t  shvagent\t  shvbroker\t   shvrexec\t   shvrsh\t shvspy        tests\t    tst_chainpack_rpcmessage\t    tst_chainpack_rpcvalue\t  tst_crypt\t"]}
==> client:7 <T:RpcMessage, id:5u>i{result:[1, b"bfsview        cp2cp\t    revitestdevice\t  shvagent\t  shvbroker\t   shvrexec\t   shvrsh\t shvspy        tests\t    tst_chainpack_rpcmessage\t    tst_chainpack_rpcvalue\t  tst_crypt\t"]}
<== client:8 <T:RpcMessage, id:5u, cid:7u>i{result:[1, b"   tst_stringview\r\nbfsview.debug  cp2cp.debug  revitestdevice.debug  shvagent.debug  shvbroker.debug  shvrexec.debug  shvrsh.debug  shvspy.debug  tests.debug  tst_chainpack_rpcmessage.debug  tst_chainpack_rpcvalue.debug  tst_crypt.debug  tst_stringview.debug\r\n"]}
==> client:7 <T:RpcMessage, id:5u>i{result:[1, b"   tst_stringview\r\nbfsview.debug  cp2cp.debug  revitestdevice.debug  shvagent.debug  shvbroker.debug  shvrexec.debug  shvrsh.debug  shvspy.debug  tests.debug  tst_chainpack_rpcmessage.debug  tst_chainpack_rpcvalue.debug  tst_crypt.debug  tst_stringview.debug\r\n"]}
```
* client8 writes shell prompt to the tunnel
```
<== client:8 <T:RpcMessage, id:5u, cid:7u>i{result:[1, b"$ "]}
==> client:7 <T:RpcMessage, id:5u>i{result:[1, b"$ "]}
```
* client7 writes "exit" command to terminate remote shell and close tunnel
```
<== client:7 <T:RpcMessage, id:3u, cid:8u>i{result:[0, b"e"]}
==> client:8 <T:RpcMessage, id:3u>i{result:[0, b"e"]}
<== client:8 <T:RpcMessage, id:5u, cid:7u>i{result:[1, b"e"]}
==> client:7 <T:RpcMessage, id:5u>i{result:[1, b"e"]}
<== client:7 <T:RpcMessage, id:3u, cid:8u>i{result:[0, b"x"]}
==> client:8 <T:RpcMessage, id:3u>i{result:[0, b"x"]}
<== client:8 <T:RpcMessage, id:5u, cid:7u>i{result:[1, b"x"]}
==> client:7 <T:RpcMessage, id:5u>i{result:[1, b"x"]}
<== client:7 <T:RpcMessage, id:3u, cid:8u>i{result:[0, b"i"]}
==> client:8 <T:RpcMessage, id:3u>i{result:[0, b"i"]}
<== client:8 <T:RpcMessage, id:5u, cid:7u>i{result:[1, b"i"]}
==> client:7 <T:RpcMessage, id:5u>i{result:[1, b"i"]}
<== client:7 <T:RpcMessage, id:3u, cid:8u>i{result:[0, b"t"]}
==> client:8 <T:RpcMessage, id:3u>i{result:[0, b"t"]}
<== client:8 <T:RpcMessage, id:5u, cid:7u>i{result:[1, b"t"]}
==> client:7 <T:RpcMessage, id:5u>i{result:[1, b"t"]}
<== client:7 <T:RpcMessage, id:3u, cid:8u>i{result:[0, b"\r"]}
==> client:8 <T:RpcMessage, id:3u>i{result:[0, b"\r"]}
```