# Service providers

SHV use concept of so called `providers`. Provider can provide values of shv node/device which are not known to node, but has strong relationship to it, for example: history, configuration, visualization, etc.

## ShvPath syntax
### Down calls
Down calls are used when call of provided method on mounted broker is needed.

`shv/path/mounted-brker/service:/node1/node2` will forward request to `mounted-broker` where method on path `service/node1/node2` is called.

example:

get history from first slave broker on path `shv/cze/prg` for node `shv/cze/prg/pow/bfs/1`
```
shv/cze/prg/history:/pow/bfs/1
```

### Up calls
Up calls are used to call method of parent broker providers

`:service@broker-id/node/shv/path` or `:provider@broker-id/./node/shv/path`

* `broker-id` can be ommited 
* `./` dot is replaced with mount-point of calling node if the service provider is found.

example:

get `config` for `provided/path` from first ascendant broker providing the `config` service for calling node
```
:config/./provided/path
```

### Find provider in ascendant master broker
`:provider/shv/path/provided/node` or `:provider/./p/a/t/h`

example:

find my config on first master broker, which provides `config` service
```
:config/.
```
