# Login example
## Plain password
Client connects to server and than it calls the method [[hello | Well-known-methods#hello]]
```
<1:1,8:1,10:"hello">i{}
```
server replies with random nonce
```
<1:1,8:1>i{2:{"nonce":"65673561"}}
```
client replies with [[login | Well-known-methods#login]] call, note that the `nonce` sent by server is not used here, because `PLAIN` password is used
```
<1:1,8:2,10:"login">i{1:{"login":{"password":"good password","type":"PLAIN","user":"tester"},"options":{"idleWatchDogTimeOut":180}}}
```
server replies with `clientId` in case of success
```
<1:1,8:2>i{2:{"clientId":2}}
```
when anything is wrong (password or user-name), then server replies with error
```
<1:1,8:16>i{3:i{1:8,2:"Invalid authentication for user: tester reason: Invalid password. at: 127.0.0.1:33920"}}
```
## SHA1 password
```
==> <1:1,8:17,10:"hello">i{}
<== <1:1,8:17>i{2:{"nonce":"1429255113"}}
==> <1:1,8:18,10:"login">i{1:{"login":{"password":"0b72f013e8b65a6a57386f0ec3b85e2517b500bc","type":"SHA1","user":"tester"},"options":{"idleWatchDogTimeOut":180}}}
<== <1:1,8:18>i{2:{"clientId":4}}
```