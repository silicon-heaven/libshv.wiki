# Shv access control

1. Each user has list of roles defined and accessible to shvbroker
1. Each SHV method defines its `accessLevel` as a number >= 0 or string. String form of access level is called `role`.
1. When client calls the RPC method, then shvbroker check access list (ACL) for all the user's roles and picks record matching the request with longest `shvPath` and get the `accessLevel` on it. If there is no such a record found, then 'Operation not permitted' RPC error is returned.
1. If `accessLevel` for `shvPath` is found, it is added to RPC message metadata (key `acl`) and sent to client. It is up to the client implementation whether it checks the `accessLevel` or not.
1. Tunnel RPC calls are not subject of access control. The fact that client rights to call open tunnel method on `shvPath` is enough to authorize it for the tunnel operations. 
1. `role` (string form of `accessLevel`) should be translated to the number as the message goes thorough shv brokers tree. If string `accessLevel` is passed to called method, it is considered to be equal 0.