# Shv access control
## Access Grant find algorithm
1. Each user has list of roles defined and accessible to shvbroker. Each role has property `weight` of type `int` defined.
1. Each SHV method defines its `accessLevel` as a number > 0 or string which must be convertible to access level int by node, see method `ShvNode::grantToAccessLevel(...)`. `accessLevel == 0` means no-access.
1. When client calls the RPC method, then shvbroker check access list (ACL) for all the user's `roles sorted by weight DESC`. 
1. roles are searched from highest `weight` to lowest 
1. Each role is searched for longest `shvPath` match.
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
  * if `grant` field IS SET, then RpcMessage is forwarded downstream with original grant unchanged. Request is authorized by master broker. 
  * if `grant` field IS NOT SET, then role `masterBroker` is used in access grant resolution using `access` table. This is used mainly for service calls as (un)subscribe propagation to slave brokers etc. 
* If client receives RpcMessage
  * Access grant from RpcMessage is converted to `accessLevel` by method `ShvNode::grantToAccessLevel(...)` on client implementation.
