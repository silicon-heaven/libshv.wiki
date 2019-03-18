# Provided SHV values

SHV use concept of so called `providers`. Provider can provide values of shv node/device which are not known to node, but has strong relationship to it, for example: history, configuration, visualization, etc.

## ShvPath syntax

### Use provider in current broker
`provider/shv/path/provided/node`

### Find provider in descendant slave broker
`provider:/shv/path/provided/node`

example:

get history from first slave broker on shv path, which provides `history` service
```
`history:/shv/path/provided/node`
```

### Find provider in ascendant master broker
`:provider/shv/path/provided/node` or `:provider/.`

example:

find my config on first master broker, which provides `config` service
```
`:config/.`
```
