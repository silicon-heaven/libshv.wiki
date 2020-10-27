# Service providers, attached dirs

SHV use concept of so called `providers`. Provider can provide values of shv node/device which are not known to node, but has strong relationship to it, for example: history, configuration, visualization, etc. Provider can attach dir to SHV node to provide axtra functionality (nodes, methods) if they are not provided by SHV node itself.

## Attached nodes
### Up-tree calls
#### Provider call with relative path
* `foo~:/path` - first up-tree `foo` provider call
* `foo@bar~:/path` - `foo` provider on broker named `bar` call
* `foo@~:/path` - `foo` provider on root broker call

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

* `config~:/device.conf` my config, absolute path: `config/my/device/device.conf`
* `config~:/gps/device.conf` my config `gps` node, absolute path: `config/my/device/gps/device.conf`
* `sites~:/_files/anca.conf`

##### Access control
Each node has right to read/write it's attached nodes. Requests are forwarded to service provider with access role 'wr'. Note, that service provider path cannot be absolute, it is always relative to caller node mount point.

#### Provider call with absolute path
same as relative path, but path is not extended by prepending caller node mount path

Use-case: Reading attached nodes of other node
* `service|:/path` - first upstream provider call
* `service@name|:/path` - provider with name call
* `service@|:/path` - root provider call

### Access control
If service provider path is absolute, then roles of calling sub-broker are used to resolve access rights.

