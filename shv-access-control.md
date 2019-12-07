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
* `Int`, then it is `accessLevel` as `Int`.
  * If it is forwarded to slave broker, then it will be forwarded to client without checks. Request is authorized by master broker.
  * If it is forwarded to shv client, then it is `accessLevel`.
* `String`, then id is `Role`.
  * If it is forwarded to slave broker, then it will be forwarded to client without checks. Request is authorized by master broker.
  * If it is forwarded to shv client, then it will be converted to `accessLevel` by method `ShvNode::grantToAccessLevel(...)`
* `String` of meta type `ForwardedRole`.
  * If it is forwarded to slave broker, then it will be checked by `Access Grant find algorithm` again.
  * If it is forwarded to shv client, then it will be converted to `accessLevel` by method `ShvNode::grantToAccessLevel(...)`
* `IMap` of meta type `UserLogin`.
  * If it is forwarded to slave broker, then
    * User login is checked and its roles on slave broker are found.
    * `Access Grant find algorithm` is run again
  * If it is forwarded to shv client, then it will be converted to `accessLevel` by method `ShvNode::grantToAccessLevel(...)`