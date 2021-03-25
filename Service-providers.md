# Service providers, attached dirs

SHV use concept of so called `providers`. Provider can provide values of shv node/device which are not known to node, but has strong relationship to it, for example: history, configuration, visualization, etc. Provider can attach dir to SHV node to provide axtra functionality (nodes, methods) if they are not provided by SHV node itself.

## Up-tree calls (towards the root)
### Provider call with relative path
* `foo@bar~:/path` - `foo` provider on broker with ID `bar` call
* `foo~:/path` - first up-tree `foo` provider call, do not use in production environment, since first up-tree provider might change when some provider connectivity is lost
* `foo@~:/path` - `foo` provider on root broker call, do not use in production environment, since root node might change when some up-tree broker connectivity is lost

`path` is extended by caller node mount-path. Broker root node `service` is searched for `path`. If path is not found request is sent to parent broker then to its parent, etc. until it is found.

#### examples:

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

#### Access control
Each node has right to read/write it's attached nodes. Requests are forwarded to service provider with access role 'wr'. Note, that service provider path cannot be absolute, it is always relative to caller node mount point.

### Provider call with absolute path
same as relative path, but path is not extended by prepending caller node mount path

Use-case: Reading attached nodes of other node
* `service@broker123|:/path` - provider at broker with ID == `broker123` call
* `service|:/path` - first upstream provider call, do not use in production environment, since first up-tree provider might change when some provider connectivity is lost
* `service@|:/path` - root provider call, do not use in production environment, since root node might change when some broker connectivity is lost

Note: `service-foo|:/path` is not resolved on local broker to path `service/path` if the local broker has the `service-foo` mounted. This might seem in-intuitive, but it is consistent with relative path resolving strategy. 

#### Access control
If service provider path is absolute, then roles of calling sub-broker are used to resolve access rights.

### Notes
1. Service providers calls without `broker-id` specified can be ambiguous in case that some broker in hierarchy will disconnect from it's parent. This broker becomes to be a new `root`. Client does not recognize this. 
   * There is one use-case for this. ServiceProviders replicate its sub-tree from master, so it does not matter which one will answer to the RPC request, since responses should be always the same. But I'm still not sure if this feature can be useful. Rather not.
1. `broker-id` of first super-broker can be discovered by call: `.broker/app/masterBrokerId()` on current broker. Calling `.broker@master-id|:/app/masterBrokerId()` on discovered broker will return ID of the `master-id` broker master one. 
1. There is still risk, that particular service provider will be disconnected during up-tree introspection. `.broker@super-id|:/app/providedServices()` can fix this.

## Down-tree calls (DRAFT)

* `foo@bar>:/path/to/the/node` - `foo` provider will be called on first up-tree broker with id == `bar` 
* `.broker/app/slaveBrokerId("shv/path/to/the/node")` - returns ID first slave broker along the `path/to/the/node`. Let returns for example `slaveA` and let `slaveA` broker is mounted on `shv/path/to` and exports path `shv`
* `.broker@slaveA>:/app/slaveBrokerId("shv/the/node")` - will returns ID first slave broker of broker with `id == slaveA` along the `path/to/the/node`.

### Notes
1. Slave broker have to somehow translate path from request to it's address space. 
   * For example:  `history@slave-mpk>:/shv/pol/ols/mpk/tram/sig/zoneA1-predator/anca1` will be processed by `slave-mpk` sub-broker as `history/tram/sig/zoneA1-predator/anca1` because `slave-mpk` broker exports `shv/mpk`
