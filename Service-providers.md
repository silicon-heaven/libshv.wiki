# WIP: Service providers, attached dirs

SHV use concept of so called `providers`. Provider can provide values of shv node/device which are not known to node, but has strong relationship to it, for example: history, configuration, visualization, etc. Provider can attach dir to SHV node to provide axtra functionality (nodes, methods) if they are not provided by SHV node itself.

## Attached nodes
### attached dir path segment
* `service^/path` - first upstream provider call
* `service@config^/path` - provider named `config` call
* `service@^/path` - root provider call

### Provider call
`path` is extended by caller node mount-path. Broker root node `service` is searched for `path`. If path is not found request is sent to parent broker then to its parent, etc. until it is found.

examples:

```
+- shv
|  +- my
|     +- device
+- config
|  +- my
|     +- device
|        +- gps
+- history
   ...
```

* `config^` my config, absolute path: `config/my/device`
* `config^/gps` my config `gps` node, absolute path: `config/my/device/gps`

### Access control
Each node has right to read it's attached nodes, so `service:` namespace is not checked for access rights. Note, that service provider path cannot be absolute, it is always relative to caller node mount point.

`node1` cannot read `node2` attached properties because it is mounted on other path.

## Calling service providers on absolute paths
Use-case: Reading attached nodes of other node
* `service|/path` - first upstream provider call
* `service@name|/path` - provider with name call
* `service@|/path` - root provider call

### Access control
If service provider path is absolute, then roles of calling sub-broker are used to resolve access rights.

