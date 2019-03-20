# Service providers

SHV use concept of so called `providers`. Provider can provide values of shv node/device which are not known to node, but has strong relationship to it, for example: history, configuration, visualization, etc.

## ShvPath syntax
### Direct calls
Direct calls are used when call of provided method on mounted broker is needed.

`shv/path/mounted-brker/service:/node1/node2` will forward request to `mounted-broker` where method on path `service/node1/node2` is called.

example:

get history from slave broker on path `shv/cze/prg` for node `shv/cze/prg/pow/bfs/1`
```
shv/cze/prg/history:/pow/bfs/1
```

### Down calls
Down calls are used to call method of parent broker providers. Request is send up-stream to parent brokers until provide is found 

Up-calls path can be subscribed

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
### Absolute paths calls
special case of up-call, when broker-id is left empty

examples:

get value on `shv/cze/prg/pow/bfs/1` from slave broker connected client
```
<shv@/cze/prg/pow/bfs/1
```
### Up calls
Up calls are used to call method of parent broker providers. Request is send up-stream to parent brokers until provide is found 

Up-calls path can be subscribed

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
