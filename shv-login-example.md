# Login example
Client connects to server and than it calls the method `hello` [[Well-known-methods#hello]]
```
<1:1,8:1,10:"hello">i{}
```
server replies with random nonce
```
<1:1,8:1>i{2:{"nonce":"65673561"}}
```
client replies with `login` call [[Well-known-methods#login]]
```
<1:1,8:2,10:"login">i{1:{"login":{"password":"good password","type":"PLAIN","user":"tester"},"options":{"idleWatchDogTimeOut":180}}}
<1:1,8:2>i{2:{"clientId":2}}
```