# Shv access control

1. Each user has list of roles defined and accessible to shvbroker
1. Each SHV method defines its `accessGrant` as a number >= 0 or string which must be convertible to access level int by node, see method `ShvNode::grantToAccessLevel(...)`. 
1. When client calls the RPC method, then shvbroker check access list (ACL) for all the user's roles and picks record matching the request with longest `shvPath` and get the `accessLevel` on it. If there is no such a record found, then 'Operation not permitted' RPC error is returned.
1. If `accessLevel` for `shvPath` is found, it is added to RPC message metadata (int key == `accessGrant`) and sent to client. It is up to the client implementation whether it checks the `accessGrant` or not.
1. Tunnel RPC calls are not subject of access control. The fact that client rights to call open tunnel method on `shvPath` is enough to authorize it for the tunnel operations. 
