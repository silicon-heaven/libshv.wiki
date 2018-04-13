# Well known methods

## ls
list node children

`ls()` or `ls(node_id_pattern)` or `ls([node_id_pattern, method_1, ..., method_n])`

* node_id_pattern: currently supported are `empty string` to list all children or `node_id` to call methods on particular node or discover if node exists
* method: `method_name` or `[method_name, param]` will be called for each child and ret value is returned in result

* return: [[node_id_1 [, ret_1, ..., ret_n], ..., [node_id_n [, ret_1, ..., ret_n]]

## dir
list node methods

`dir()` or `dir(method_name_pattern)` or `dir([method_pattern, attributes])`

* method_name_pattern: currently supported are `empty string` to list all methods or `method_name` to get attributes of particular method or discover if method with `method_name` exists
* attributes: bitfield of method attribute values to return. Currently supported attributes:
  1. `Signature` = 1 << 0
  1. `IsSignal` = 1 << 1 

* return: [[method_1 [, attr_val_1, ..., attr_val_n], ..., [node_id_n [, attr_val_1, ..., attr_val_n]]

## get
get node value

## set
set node value

## chng
node value changed notification, cannot be called explicitly