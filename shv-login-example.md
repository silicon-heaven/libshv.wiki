# Login example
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