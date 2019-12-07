# Shv access control

1. Each user has list of roles defined and accessible to shvbroker. Each role has property `weight` of type `int` defined.
1. Each SHV method defines its `accessLevel` as a number > 0 or string which must be convertible to access level int by node, see method `ShvNode::grantToAccessLevel(...)`. `accessLevel == 0` means no-access.
1. When client calls the RPC method, then shvbroker check access list (ACL) for all the user's `roles sorted by weight DESC`. 
1. Each role is serached for longest `shvPath` match.
1. If shvPath match is found then `grant` assigned is used. 
1. If no shvPatch match is found for no user role, then 'Operation not permitted' RPC error is returned.
1. If `grant` is found, it is added to RPC message metadata (int key == `accessGrant`) and sent to client. It is up to the client implementation whether it checks the `accessGrant` or not.

