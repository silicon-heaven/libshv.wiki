# Shv access control
## Access Grant find algorithm
1. Each user has list of roles defined and accessible to shvbroker. Each role has property `weight` of type `int` defined.
1. Each SHV method defines its `accessLevel` as a number > 0 or string which must be convertible to access level int by node, see method `ShvNode::grantToAccessLevel(...)`. `accessLevel == 0` means no-access.
1. When client calls the RPC method, then shvbroker check access list (ACL) for all the user's `roles sorted by weight DESC`. 
1. Each role is serached for longest `shvPath` match.
1. If shvPath match is found then `grant` assigned is used. 
1. If no shvPatch match is found for no user role, then 'Operation not permitted' RPC error is returned.
1. If `grant` is found, it is added to RPC message metadata (int key == `accessGrant`) and sent to client. It is up to the client implementation whether it checks the `accessGrant` or not.

## Access Grant
Acces grant is rpc value of next forms:
* `Int`, then it is `accessLevel`.
* `String`, then id is `Role`.
* `IMap`, then it is `AccessGrant`, meta type `AccessGrant` is optional. 
  * Possible fields: Type = 1, NotResolved, Role, AccessLevel, User, Password, LoginType

Access grants in client requests are removed by broker form security reasons. Only broker can set this field in RpcRequest. 

* If slave broker receives RpcMessage 
  * if `NotResolved` field is set, then grant is checked by `Access Grant find algorithm` and rewritten to new access grant found. RpcMessage is forwarded downstream with new grant set. New grant might  be resolved or not, it depends on slave broker ACL config.
  * if `NotResolved` field is not set, then RpcMessage is forwarded downstream with original grant unchanged. Request is authorized by master broker. 
* If client receives RpcMessage
  * `NotResolved` field is ignored.
  * Access grant from RpcMessage is converted to `accessLevel` by method `ShvNode::grantToAccessLevel(...)` on client implementation.
