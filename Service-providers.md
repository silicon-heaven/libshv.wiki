# Service providers, attached dirs

SHV use concept of so called `providers`. Provider can provide values of shv node/device which are not known to node, but has strong relationship to it, for example: history, configuration, visualization, etc. Provider can attach dir to SHV node to be enable others call its SHV methods even if they are not provided by called SHV node itself.

## ShvPath syntax
### attached dir path segment
* `service:/node/path` - provider up call

### Provider up call
Root node `service` of caller broker is searched for `node/path`. If path is not found request is sent to parent brokers until it is found.

If path starts with `.` then `.` is replaced with mount-path of the caller.

examples:

my config
```
config:/.
```

config of node's child `nd1`
```
config:/./nd1
```
