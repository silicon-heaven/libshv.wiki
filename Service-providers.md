# Service providers, attached dirs

SHV use concept of so called `providers`. Provider can provide values of shv node/device which are not known to node, but has strong relationship to it, for example: history, configuration, visualization, etc. Provider can attach dir to SHV node to be enable others call its SHV methods even if they are not provided by called SHV node itself.

## ShvPath syntax
### attached dir path segment
* `service:` - Direct call
* `>service:` - Down call
* `<service:` or `<service@broker-id:` - Up call

### Direct call
Direct calls are used when call of provided method on certain mounted broker is needed.

`shv/path/mounted-brker/service:/node1/node2` will forward request to `mounted-broker` where method on path `service/node1/node2` is called.

If no broker is mounted on path before the provider path segment, then error is thrown.

example:

get history from slave broker on path `shv/cze/prg` for node `shv/cze/prg/pow/bfs/1`
```
shv/cze/prg/history:/pow/bfs/1
```

### Down calls
Down calls are used to call method of descendant broker providers. Request is send down via shv-path until broker with provided service if found 

`node/shv/path/>service@broker-id:/path/rest`

* `broker-id` can be ommited 
* `./` dot is replaced with mount-point of calling node if the service provider is found.

examples:

my config
```
<config:/.
```

config of node's child `nd1`
```
:config/./nd1
```
### Absolute paths calls
special case of up-call, when broker-id is left empty

examples:

get value on `shv/cze/prg/pow/bfs/1` from slave broker connected client
```
<shv@/cze/prg/pow/bfs/1
```
### Up calls
Up calls are used to call method of parent broker providers. Request is send up-stream to parent brokers until provide is found 


`<service@broker-id:/node/shv/path` or `<provider@broker-id:/./node/shv/path`

* `broker-id` can be ommited 
* `./` dot is replaced with mount-point of calling node if the service provider is found.

examples:

my config
```
<config:/.
```

config of node's child `nd1`
```
:config/./nd1
```
